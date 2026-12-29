<script lang="ts">
  import {
    LabelPresetSchema,
    type LabelPreset,
    type LabelProps,
    type LabelShape,
    type LabelSplit,
    type LabelUnit,
    type MirrorType,
    type PreviewPropsOffset,
    type TailAlign,
    type TailPosition,
  } from "$/types";
  import { printerInfo, printerMeta } from "$/stores/app";
  import { tr } from "$/utils/i18n";
  import { DEFAULT_LABEL_PRESETS } from "$/defaults";
  import type { StandardLabelTemplate } from "$/standard_labels";
  import LabelPreviewSvg from "$/components/designer-controls/LabelPreviewSvg.svelte";
  import LabelTemplatePicker from "$/components/designer-controls/LabelTemplatePicker.svelte";
  import type { MaterialIcon } from "$/styles/mdi_icons";
  import { onMount, tick } from "svelte";
  import { LocalStoragePersistence } from "$/utils/persistence";
  import type { PrintDirection } from "@mmote/niimbluelib";
  import MdIcon from "$/components/basic/MdIcon.svelte";
  import { Toasts } from "$/utils/toasts";
  import { FileUtils } from "$/utils/file_utils";
  import DpiSelector from "$/components/designer-controls/DpiSelector.svelte";
  import { z } from "zod";
  import AppModal from "$/components/basic/AppModal.svelte";
  import { appConfirm } from "$/stores/confirm";

  interface Props {
    labelProps: LabelProps;
    onChange: (newProps: LabelProps) => void;
    onClose?: () => void;
  }

  let { labelProps, onChange, onClose }: Props = $props();

  const tailPositions: TailPosition[] = ["right", "bottom", "left", "top"];
  const tailAligns: TailAlign[] = ["start", "center", "end"];
  const tailAlignIcons: Record<TailAlign, MaterialIcon> = {
    start: "align_vertical_top",
    center: "align_vertical_center",
    end: "align_vertical_bottom",
  };
  const printDirections: PrintDirection[] = ["left", "top"];
  const labelShapes: LabelShape[] = ["rect", "rounded_rect", "circle"];
  const labelSplits: LabelSplit[] = ["none", "vertical", "horizontal"];
  const mirrorTypes: MirrorType[] = ["none", "flip", "copy"];

  let labelPresets = $state<LabelPreset[]>(DEFAULT_LABEL_PRESETS);
  let selectedPresetIndex = $state<number>(-1);
  let selectedTemplateLabel = $state<string>("");
  let templatePickerOpen = $state<boolean>(false);

  let title = $state<string | undefined>("");
  let prevUnit: LabelUnit = "mm";
  let unit = $state<LabelUnit>("mm");
  let dpmm = $state<number>(8);
  let width = $state<number>(0);
  let height = $state<number>(0);
  let printDirection = $state<PrintDirection>("left");
  let shape = $state<LabelShape>("rect");
  let split = $state<LabelSplit>("none");
  let splitParts = $state<number>(2);
  let tailLength = $state<number>(0);
  let tailPos = $state<TailPosition>("right");
  let tailAlign = $state<TailAlign>("center");
  let mirror = $state<MirrorType>("none");
  let offset = $state<PreviewPropsOffset>({ x: 0, y: 0, offsetType: "inner" });
  let hasPresetOffset = $state<boolean>(false);
  let modalRef: AppModal;

  let warnings = $derived.by<string[]>(() => {
    let lines: string[] = [];

    const printWidth = labelProps.printDirection == "left" ? labelProps.size.height : labelProps.size.width;

    let headSize = -1;

    if ($printerInfo?.printheadWidth !== undefined) {
      headSize = $printerInfo.printheadWidth;
    } else if ($printerMeta?.printheadPixels !== undefined) {
      headSize = $printerMeta.printheadPixels;
    }

    if (headSize > 0) {
      if (printWidth > headSize) {
        lines.push($tr("params.label.warning.width") + ` ${printWidth} > ${headSize}`);
      }
    }

    if ($printerMeta?.printDirection !== undefined && $printerMeta?.printDirection !== labelProps.printDirection) {
      let text = $tr("params.label.warning.direction") + " ";
      if ($printerMeta.printDirection == "left") {
        text += $tr("params.label.direction.left");
      } else {
        text += $tr("params.label.direction.top");
      }
      lines.push(text);
    }

    if (printWidth % 8 !== 0) {
      lines.push($tr("params.label.warning.div8"));
    }

    return lines;
  });

  const onApply = () => {
    let newWidth = width;
    let newHeight = height;
    let newTailLength = tailLength;

    // mm to px
    if (unit === "mm") {
      newWidth *= dpmm;
      newHeight *= dpmm;
      newTailLength *= dpmm;
    }

    // limit min size
    newWidth = newWidth < dpmm ? dpmm : newWidth;
    newHeight = newHeight < dpmm ? dpmm : newHeight;

    // width must me multiple of 8
    if (printDirection === "left") {
      newHeight -= newHeight % 8;
    } else {
      newWidth -= newWidth % 8;
    }

    onChange({
      printDirection: printDirection,
      size: {
        width: Math.floor(newWidth),
        height: Math.floor(newHeight),
      },
      shape,
      split,
      splitParts,
      tailPos,
      tailAlign,
      tailLength: Math.floor(newTailLength),
      mirror,
      offset: hasPresetOffset ? { ...offset } : undefined,
    });
  };

  /** Apply common geometry/split/tail fields shared by saved presets and standard templates. */
  const applyPresetFields = (tpl: Omit<LabelPreset, "dpmm" | "unit">) => {
    printDirection = tpl.printDirection;
    width = tpl.width;
    height = tpl.height;
    title = tpl.title ?? "";
    shape = tpl.shape ?? "rect";
    split = tpl.split ?? "none";
    splitParts = tpl.splitParts ?? 2;
    tailPos = tpl.tailPos ?? "right";
    tailAlign = tpl.tailAlign ?? "center";
    tailLength = tpl.tailLength ?? 0;
    mirror = tpl.mirror ?? "none";
    hasPresetOffset = tpl.offset !== undefined;
    offset = tpl.offset !== undefined ? { ...tpl.offset } : getFallbackOffset();
  };

  const onLabelPresetSelected = (idx: number) => {
    const preset = labelPresets[idx];
    if (preset === undefined) return;
    selectedPresetIndex = idx;
    selectedTemplateLabel = preset.title || `${preset.width}×${preset.height}${preset.unit}`;
    dpmm = preset.dpmm;
    prevUnit = preset.unit;
    unit = preset.unit;
    applyPresetFields(preset);
  };

  const onStandardTemplateSelected = (tpl: StandardLabelTemplate) => {
    // Keep the user's current `dpmm` so each standard mm size works for both 203 and 300 dpi printers.
    selectedPresetIndex = -1;
    selectedTemplateLabel = tpl.title;
    prevUnit = "mm";
    unit = "mm";
    applyPresetFields(tpl);
  };

  const applyAndClose = () => {
    onApply();
    modalRef.hide();
  };

  const onLabelPresetDelete = (idx: number) => {
    const result = [...labelPresets];
    result.splice(idx, 1);
    labelPresets = result;

    if (selectedPresetIndex === idx) {
      selectedPresetIndex = -1;
      selectedTemplateLabel = "";
    } else if (selectedPresetIndex > idx) {
      selectedPresetIndex--;
    }

    LocalStoragePersistence.saveLabelPresets(labelPresets);
  };

  const getFallbackOffset = (): PreviewPropsOffset => {
    try {
      const savedOffset = LocalStoragePersistence.loadSavedPreviewProps()?.offset;
      if (savedOffset !== undefined) {
        return { ...savedOffset };
      }
    } catch (e) {
      console.warn("Preview offset load error:", e);
    }

    return { x: 0, y: 0, offsetType: "inner" };
  };

  const onOffsetChange = () => {
    hasPresetOffset = true;
  };

  const makeLabelPreset = (): LabelPreset => ({
    dpmm,
    printDirection,
    unit,
    width,
    height,
    title,
    shape,
    split,
    splitParts,
    tailPos,
    tailAlign,
    tailLength,
    mirror,
    offset: { ...offset },
  });

  const onLabelPresetExport = (idx: number) => {
    try {
      FileUtils.saveLabelPresetAsJson(labelPresets[idx]);
    } catch (e) {
      Toasts.zodErrors(e, "Preset save error:");
    }
  };

  const onLabelPresetAdd = () => {
    const newPresets = [...labelPresets, makeLabelPreset()];
    try {
      LocalStoragePersistence.saveLabelPresets(newPresets);
      labelPresets = newPresets;
    } catch (e) {
      Toasts.zodErrors(e, "Presets save error:");
    }
  };

  const onLabelPresetReplace = async () => {
    if (selectedPresetIndex === -1) {
      return;
    }

    const confirmResult = await appConfirm({
      title: $tr("editor.warning.save"),
      buttons: ["yes", "no"],
    });

    if (confirmResult !== "yes") {
      return;
    }

    const newPresets = [...labelPresets];
    newPresets[selectedPresetIndex] = makeLabelPreset();

    try {
      LocalStoragePersistence.saveLabelPresets(newPresets);
      labelPresets = newPresets;
    } catch (e) {
      Toasts.zodErrors(e, "Presets save error:");
    }
  };

  const onFlip = () => {
    let widthTmp = width;
    width = height;
    height = widthTmp;
    printDirection = printDirection === "top" ? "left" : "top";
  };

  const onUnitChange = () => {
    if (prevUnit === "mm" && unit === "px") {
      width = Math.floor(width * dpmm);
      height = Math.floor(height * dpmm);
      tailLength = Math.floor(tailLength * dpmm);
    } else if (prevUnit === "px" && unit === "mm") {
      width = Math.floor(width / dpmm);
      height = Math.floor(height / dpmm);
      tailLength = Math.floor(tailLength / dpmm);
    }
    prevUnit = unit;
  };

  const fillWithCurrentParams = () => {
    prevUnit = "px";
    width = labelProps.size.width;
    height = labelProps.size.height;
    printDirection = labelProps.printDirection;
    shape = labelProps.shape ?? "rect";
    split = labelProps.split ?? "none";
    splitParts = labelProps.splitParts ?? 2;
    tailPos = labelProps.tailPos ?? "right";
    tailAlign = labelProps.tailAlign ?? "center";
    tailLength = labelProps.tailLength ?? 0;
    mirror = labelProps.mirror ?? "none";
    hasPresetOffset = labelProps.offset !== undefined;
    offset = labelProps.offset !== undefined ? { ...labelProps.offset } : getFallbackOffset();
    onUnitChange();
  };

  const onImportClicked = async () => {
    try {
      const contents = await FileUtils.pickAndReadSingleTextFile("json");
      const rawData = JSON.parse(contents);
      const imported = FileUtils.parseSingleOrList(rawData, LabelPresetSchema);
      const items = imported.kind === "single" ? [imported.item] : imported.items;

      if (items.length === 0) {
        return;
      }

      const presets = [...labelPresets, ...items];
      LocalStoragePersistence.saveLabelPresets(presets);
      labelPresets = presets;
      selectedPresetIndex = -1;
    } catch (e) {
      if (e instanceof z.ZodError) {
        Toasts.zodErrors(e, "Presets load error:");
      } else {
        Toasts.error(e);
      }
    }
  };

  const onExportClicked = () => {
    try {
      FileUtils.saveLabelPresetsAsJson(labelPresets);
    } catch (e) {
      Toasts.zodErrors(e, "Presets save error:");
    }
  };

  onMount(() => {
    const defaultPreset: LabelPreset = DEFAULT_LABEL_PRESETS[0];
    prevUnit = defaultPreset.unit;
    unit = defaultPreset.unit;
    applyPresetFields(defaultPreset);

    try {
      const savedPresets: LabelPreset[] | null = LocalStoragePersistence.loadLabelPresets();
      if (savedPresets !== null) {
        labelPresets = savedPresets;
      }
    } catch (e) {
      Toasts.zodErrors(e, "Presets load error:");
    }

    tick().then(() => fillWithCurrentParams());
  });

  $effect(() => {
    if (shape === "circle" && split !== "none") split = "none";
  });

  $effect(() => {
    // Tails are supported on any non-circle label (including unsplit labels).
    if (shape === "circle" || tailLength < 0) tailLength = 0;
  });

  $effect(() => {
    if (mirror === "flip" && splitParts !== 2) mirror = "copy";
  });
</script>

<AppModal title={$tr("params.label.menu_title")} {onClose} bind:this={modalRef} size="lg">
  <div class="d-flex flex-wrap gap-1 mb-2">
    <button class="btn btn-sm btn-outline-secondary" onclick={onImportClicked}>
      <MdIcon icon="data_object" />
      {$tr("params.label.import")}
    </button>
    <button class="btn btn-sm btn-outline-secondary" onclick={onExportClicked}>
      <MdIcon icon="data_object" />
      {$tr("params.label.export_all")}
    </button>
    <button
      type="button"
      class="btn btn-sm {templatePickerOpen ? 'btn-primary' : 'btn-outline-secondary'}"
      onclick={() => (templatePickerOpen = !templatePickerOpen)}
      aria-expanded={templatePickerOpen}>
      <MdIcon icon="view_module" />
      {$tr("params.label.load_template")}
    </button>
    {#if selectedPresetIndex !== -1}
      <button
        type="button"
        class="btn btn-sm btn-outline-secondary"
        onclick={() => onLabelPresetExport(selectedPresetIndex)}
        title={$tr("params.label.export")}>
        <MdIcon icon="download" />
      </button>
      <button
        type="button"
        class="btn btn-sm btn-outline-danger"
        onclick={() => onLabelPresetDelete(selectedPresetIndex)}
        title={$tr("params.label.delete")}>
        <MdIcon icon="delete" />
      </button>
    {/if}
  </div>

  <LabelTemplatePicker
    bind:open={templatePickerOpen}
    presets={labelPresets}
    {selectedPresetIndex}
    selectedLabel={selectedTemplateLabel}
    onPresetSelected={onLabelPresetSelected}
    onStandardSelected={onStandardTemplateSelected} />

  <div class="label-preview border rounded d-flex justify-content-center align-items-center p-2 mb-1">
    <LabelPreviewSvg
      {width}
      {height}
      {printDirection}
      {shape}
      {split}
      {splitParts}
      {tailPos}
      {tailAlign}
      {tailLength}
      caption={title?.trim() || `${width}×${height}${unit}`} />
  </div>

  <div class="mb-2 text-secondary small">
    {$tr("params.label.current")}
    {labelProps.size.width}x{labelProps.size.height}
    {$tr("params.label.px")}
    {#if labelProps.printDirection === "top"}
      ({$tr("params.label.direction")} {$tr("params.label.direction.top")})
    {:else if labelProps.printDirection === "left"}
      ({$tr("params.label.direction")} {$tr("params.label.direction.left")})
    {/if}
  </div>

  {#each warnings as line (line)}
    <div class="mb-1 text-warning">{line}</div>
  {/each}

  <div class="input-group flex-nowrap input-group-sm mb-2">
    <span class="input-group-text">{$tr("params.label.label_title")}</span>
    <input class="form-control" type="text" bind:value={title} />
  </div>

  <div class="input-group flex-nowrap input-group-sm mb-2">
    <span class="input-group-text">{$tr("params.label.size")}</span>
    <input class="form-control" type="number" min="1" step={unit === "px" ? 8 : 1} bind:value={width} />
    <button class="btn btn-sm btn-secondary" onclick={onFlip}><MdIcon icon="swap_horiz" /></button>
    <input class="form-control" type="number" min="1" step={unit === "px" ? 8 : 1} bind:value={height} />
    <select class="form-select" bind:value={unit} onchange={onUnitChange}>
      <option value="mm"> {$tr("params.label.mm")}</option>
      <option value="px"> {$tr("params.label.px")}</option>
    </select>
  </div>

  {#if unit !== "px"}
    <DpiSelector bind:value={dpmm} />
  {/if}

  <div class="input-group flex-nowrap input-group-sm print-dir-switch mb-2" role="group">
    <span class="input-group-text w-100">{$tr("params.label.direction")}</span>
    {#each printDirections as v (v)}
      <input
        type="radio"
        class="btn-check"
        name="print-dir"
        id="print-dir-{v}"
        autocomplete="off"
        bind:group={printDirection}
        value={v} />
      <label class="btn btn-outline-secondary px-3" for="print-dir-{v}">
        <div class="svg-icon"></div>
      </label>
    {/each}
  </div>

  <div class="input-group flex-nowrap input-group-sm label-shape-switch mb-2" role="group">
    <span class="input-group-text w-100">{$tr("params.label.shape")}</span>
    {#each labelShapes as v (v)}
      <input
        type="radio"
        class="btn-check"
        name="label-shape"
        id="label-shape-{v}"
        autocomplete="off"
        bind:group={shape}
        value={v} />
      <label class="btn btn-outline-secondary px-3" for="label-shape-{v}">
        <div class="svg-icon"></div>
      </label>
    {/each}
  </div>

  {#if shape !== "circle"}
    <div class="input-group flex-nowrap input-group-sm label-split-switch mb-2" role="group">
      <span class="input-group-text w-100">{$tr("params.label.split")}</span>
      {#each labelSplits as v (v)}
        <input
          type="radio"
          class="btn-check"
          name="label-split"
          id="label-split-{v}"
          autocomplete="off"
          bind:group={split}
          value={v} />
        <label class="btn btn-outline-secondary px-3" for="label-split-{v}">
          <div class="svg-icon"></div>
        </label>
      {/each}
    </div>

    {#if split !== "none"}
      <div class="input-group flex-nowrap input-group-sm mb-2">
        <span class="input-group-text">{$tr("params.label.split.count")}</span>
        <input class="form-control" type="number" min="1" bind:value={splitParts} />
      </div>
    {/if}
  {/if}

  {#if split !== "none"}
    <div class="input-group flex-nowrap input-group-sm mirror-switch mb-2" role="group">
      <span class="input-group-text w-100">{$tr("params.label.mirror")}</span>
      {#each mirrorTypes as v (v)}
        <input
          type="radio"
          class="btn-check"
          name="mirror"
          id="mirror-{v}"
          autocomplete="off"
          bind:group={mirror}
          value={v} />
        <label class="btn btn-outline-secondary px-3" for="mirror-{v}">
          <div class="svg-icon"></div>
        </label>
      {/each}
    </div>
  {/if}

  {#if shape !== "circle"}
    <div class="input-group flex-nowrap input-group-sm mb-2">
      <span class="input-group-text">{$tr("params.label.tail.length")}</span>
      <input class="form-control" type="number" min="0" bind:value={tailLength} />
      <span class="input-group-text">
        {#if unit === "mm"}{$tr("params.label.mm")}{/if}
        {#if unit === "px"}{$tr("params.label.px")}{/if}
      </span>
    </div>

    {#if tailLength > 0}
      <div class="input-group flex-nowrap input-group-sm tail-pos-switch mb-2" role="group">
        <span class="input-group-text w-100">{$tr("params.label.tail.position")}</span>
        {#each tailPositions as v (v)}
          <input
            type="radio"
            class="btn-check"
            name="tail-pos"
            id="tail-{v}"
            autocomplete="off"
            bind:group={tailPos}
            value={v} />
          <label class="btn btn-outline-secondary px-3" for="tail-{v}">
            <div class="svg-icon"></div>
          </label>
        {/each}
      </div>

      <div class="input-group flex-nowrap input-group-sm mb-2" role="group">
        <span class="input-group-text w-100">{$tr("params.label.tail.align")}</span>
        {#each tailAligns as v (v)}
          <input
            type="radio"
            class="btn-check"
            name="tail-align"
            id="tail-align-{v}"
            autocomplete="off"
            bind:group={tailAlign}
            value={v} />
          <label class="btn btn-outline-secondary px-3" for="tail-align-{v}">
            <MdIcon icon={tailAlignIcons[v]} class={tailPos === "top" || tailPos === "bottom" ? "r-270" : ""} />
          </label>
        {/each}
      </div>
    {/if}
  {/if}

  <div class="input-group input-group-sm">
    <span class="input-group-text">{$tr("preview.offset")}</span>
    <span class="input-group-text"><MdIcon icon="unfold_more" class="r-90" /></span>
    <input class="form-control" type="number" bind:value={offset.x} onchange={onOffsetChange} />
    <span class="input-group-text"><MdIcon icon="unfold_more" /></span>
    <input class="form-control" type="number" bind:value={offset.y} onchange={onOffsetChange} />
    <select class="form-select" bind:value={offset.offsetType} onchange={onOffsetChange}>
      <option value="inner">{$tr("preview.offset.inner")}</option>
      <option value="outer">{$tr("preview.offset.outer")}</option>
    </select>
  </div>

  {#snippet footer()}
    <button class="btn btn-sm btn-secondary" onclick={onLabelPresetAdd}>
      {$tr("params.label.save_template")}
    </button>
    {#if selectedPresetIndex !== -1}
      <button class="btn btn-sm btn-secondary" onclick={onLabelPresetReplace}>
        {$tr("params.saved_labels.save.browser.replace")}
      </button>
    {/if}
    <button class="btn btn-sm btn-primary" onclick={applyAndClose}>{$tr("params.label.apply")}</button>
  {/snippet}
</AppModal>

<style>
  .label-preview {
    min-height: 104px;
  }

  .svg-icon {
    height: 1.5em;
    width: 1.5em;
    background-size: cover;
  }

  .tail-pos-switch .svg-icon {
    background-image: url("../assets/tail-pos.svg");
  }
  .tail-pos-switch label[for="tail-right"] .svg-icon {
    transform: rotate(0deg);
  }
  .tail-pos-switch label[for="tail-bottom"] .svg-icon {
    transform: rotate(90deg);
  }
  .tail-pos-switch label[for="tail-left"] .svg-icon {
    transform: rotate(180deg);
  }
  .tail-pos-switch label[for="tail-top"] .svg-icon {
    transform: rotate(270deg);
  }
  .print-dir-switch .svg-icon {
    background-image: url("../assets/print-dir.svg");
  }
  .print-dir-switch label[for="print-dir-top"] .svg-icon {
    transform: rotate(90deg);
  }

  .label-shape-switch label[for="label-shape-rect"] .svg-icon {
    background-image: url("../assets/shape-rect.svg");
  }
  .label-shape-switch label[for="label-shape-rounded_rect"] .svg-icon {
    background-image: url("../assets/shape-rrect.svg");
  }
  .label-shape-switch label[for="label-shape-circle"] .svg-icon {
    background-image: url("../assets/shape-circle.svg");
  }

  .label-split-switch label[for="label-split-none"] .svg-icon {
    background-image: url("../assets/shape-rrect.svg");
  }
  .label-split-switch label[for="label-split-vertical"] .svg-icon {
    background-image: url("../assets/split-vertical.svg");
    transform: rotate(90deg);
  }
  .label-split-switch label[for="label-split-horizontal"] .svg-icon {
    background-image: url("../assets/split-vertical.svg");
  }

  .mirror-switch label[for="mirror-none"] .svg-icon {
    background-image: url("../assets/mirror-none.svg");
  }
  .mirror-switch label[for="mirror-copy"] .svg-icon {
    background-image: url("../assets/mirror-copy.svg");
  }
  .mirror-switch label[for="mirror-flip"] .svg-icon {
    background-image: url("../assets/mirror-flip.svg");
  }
</style>
