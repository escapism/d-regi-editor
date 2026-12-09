<script setup lang="ts">
import { ref, computed, watch } from "vue";
import { DEFAULT_ROW } from "@/const/default";
import { selectAllText } from "@/utils/productHelper";
import { gtmTrackEvent } from "@/utils/gtm.ts";

type Row = typeof DEFAULT_ROW;

const props = defineProps<{
  allRows: Row[];
}>();

const active = ref(false);
const target = ref<Row | null>(null);

const open = (row: Row) => {
  target.value = row;
  active.value = true;
  gtmTrackEvent("bundle_dialog_open");
};

const close = () => {
  active.value = false;
};

defineExpose({ open });

const isBundle = computed(() => (target.value?.bundleItems?.length ?? 0) > 0);

// 他のセットの構成品になっている頒布物はセット化できない（入れ子防止）
const usedInBundles = computed(() => {
  const t = target.value;
  if (!t || t.id == null) return [];
  return props.allRows.filter(
    (r) => r !== t && r.bundleItems?.some((b) => b.productId === t.id),
  );
});
const canBundle = computed(
  () => isBundle.value || usedInBundles.value.length === 0,
);

// 構成品候補: IDあり・自分以外・セット以外（入れ子禁止）
const candidates = computed(() =>
  props.allRows.filter(
    (r) => r.id != null && r !== target.value && !(r.bundleItems?.length ?? 0),
  ),
);

const getBundleItem = (productId: number | null) =>
  target.value?.bundleItems?.find((b) => b.productId === productId);

const toggleBundleItem = (candidate: Row, checked: boolean) => {
  const t = target.value;
  if (!t || !canBundle.value || candidate.id == null) return;
  if (!t.stockMode) t.stockMode = "self";
  const idx = t.bundleItems.findIndex((b) => b.productId === candidate.id);
  if (checked && idx === -1) {
    t.bundleItems.push({
      productId: candidate.id,
      quantity: 1,
      setPrice: Number(candidate.price) || 0,
    });
  } else if (!checked && idx !== -1) {
    t.bundleItems.splice(idx, 1);
  }
  gtmTrackEvent("toggle_bundle_item");
};

// サムネイルのタップで選択/解除（未設定なら自動でセット化）
const onThumbTap = (candidate: Row) => {
  toggleBundleItem(candidate, !getBundleItem(candidate.id));
};

const disableBundle = () => {
  const t = target.value;
  if (!t) return;
  t.bundleItems = [];
  t.stockMode = null;
  // 自動生成したコラージュ画像が残ると解除したことが見た目で分からないので消す
  // （手動で設定した画像はそのまま残す）
  if (!t.imageManual) {
    t.image = "";
  }
  gtmTrackEvent("toggle_bundle");
};

const bundleTotal = computed(
  () =>
    target.value?.bundleItems?.reduce(
      (acc, b) => acc + (Number(b.setPrice) || 0) * (Number(b.quantity) || 0),
      0,
    ) ?? 0,
);

// セット価格は構成品から自動計算して価格欄に同期する
watch(bundleTotal, (v) => {
  if (target.value && isBundle.value) {
    target.value.price = v;
  }
});

// 構成品にR18が含まれていたらセットもR18にする
watch(
  () => target.value?.bundleItems?.map((b) => b.productId).join(",") ?? "",
  () => {
    const t = target.value;
    if (!t || !t.bundleItems?.length) return;
    const anyR18 = t.bundleItems.some(
      (b) => props.allRows.find((r) => r.id === b.productId)?.r18,
    );
    if (anyR18) t.r18 = true;
  },
);

// 構成品依存モードの実効在庫
const effectiveStock = computed(() => {
  const t = target.value;
  if (!t?.bundleItems?.length) return { stock: 0, infinite: false };
  let min: number | null = null;
  for (const b of t.bundleItems) {
    const comp = props.allRows.find((r) => r.id === b.productId);
    if (!comp) return { stock: 0, infinite: false };
    if (comp.infiniteStock) continue;
    const qty = Math.max(1, Number(b.quantity) || 1);
    const canMake = Math.floor((Number(comp.stock) || 0) / qty);
    min = min === null ? canMake : Math.min(min, canMake);
  }
  if (min === null) return { stock: 0, infinite: true };
  return { stock: min, infinite: false };
});

const candidateTitle = (productId: number) =>
  props.allRows.find((r) => r.id === productId)?.title || "名称未設定";
</script>

<template>
  <Teleport to="body">
    <Transition name="fade">
      <div v-show="active" class="overlay" @click.self="close">
        <div class="bundle-dialog" role="dialog" aria-modal="true">
          <div class="dialog-content">
            <h2>セット設定</h2>
            <p class="bundle-dialog-title">
              {{ target?.title || "名称未設定" }}
            </p>

            <p class="note">
              構成品はサムネイルをタップして選んでください。選択するとこの頒布物はセットになります。構成品にできるのはIDのある頒布物だけです。
            </p>
            <p
              class="note bundle-blocked-note"
              v-if="!isBundle && usedInBundles.length"
            >
              この頒布物は「{{
                usedInBundles.map((r) => r.title || "名称未設定").join("、")
              }}」の構成品のため、セット化できません。先にそちらのセットから構成品を外してください。
            </p>

            <ul class="bundle-thumbs" v-if="candidates.length">
              <li v-for="candidate in candidates" :key="candidate.id">
                <button
                  type="button"
                  class="bundle-thumb"
                  :class="{ 'is-selected': !!getBundleItem(candidate.id) }"
                  :disabled="!canBundle"
                  @click="onThumbTap(candidate)"
                >
                  <img v-if="candidate.image" :src="candidate.image" alt="" />
                  <span v-else class="bundle-thumb-alt">{{
                    candidate.title || "名称未設定"
                  }}</span>
                  <span v-if="candidate.image" class="bundle-thumb-title">{{
                    candidate.title || "名称未設定"
                  }}</span>
                  <span
                    class="bundle-thumb-check"
                    v-if="getBundleItem(candidate.id)"
                  >
                    <i-octicon-check-16 />
                  </span>
                </button>
              </li>
            </ul>
            <p v-else class="note">
              構成品にできる頒布物がありません（IDのある頒布物が対象です）
            </p>

            <template v-if="isBundle && target">
              <ul class="bundle-selected-list">
                <li v-for="b in target.bundleItems" :key="b.productId">
                  <span class="bundle-selected-title">{{
                    candidateTitle(b.productId)
                  }}</span>
                  <span class="with-unit">
                    <input
                      type="number"
                      min="1"
                      inputmode="decimal"
                      v-model.number="b.quantity"
                      class="bundle-item-number"
                      @focus="selectAllText"
                    />
                    <span>個</span>
                  </span>
                  <span class="with-unit">
                    <input
                      type="number"
                      min="0"
                      inputmode="decimal"
                      v-model.number="b.setPrice"
                      @focus="selectAllText"
                    />
                    <span>円/個</span>
                  </span>
                </li>
              </ul>

              <div class="bundle-stock-mode">
                <span>在庫管理:</span>
                <label class="checkbox-label">
                  <input type="radio" value="self" v-model="target.stockMode" />
                  セット独立
                </label>
                <label class="checkbox-label">
                  <input
                    type="radio"
                    value="components"
                    v-model="target.stockMode"
                  />
                  構成品依存
                </label>
                <span v-if="target.stockMode === 'components'" class="note">
                  実効在庫:
                  {{ effectiveStock.infinite ? "無制限" : effectiveStock.stock }}
                </span>
              </div>

              <div class="bundle-image-row">
                <span
                  >セット価格:
                  {{ bundleTotal.toLocaleString("ja-JP") }}円</span
                >
                <span class="note">価格欄に自動で反映されます</span>
              </div>
            </template>

            <div class="buttons-area">
              <button
                v-if="isBundle"
                type="button"
                @click="disableBundle"
                class="btn btn-cancel"
              >
                セットを解除
              </button>
              <button type="button" @click="close" class="btn">閉じる</button>
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </Teleport>
</template>

<style scoped>
.bundle-dialog {
  width: 90%;
  max-width: 720px;
  margin: auto;
}
.bundle-dialog-title {
  font-weight: 700;
}
.note {
  font-size: 0.875em;
  opacity: 0.8;
}
.bundle-blocked-note {
  color: var(--red);
  opacity: 1;
}
.bundle-thumbs {
  list-style: none;
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(88px, 1fr));
  gap: 1px;
  margin: 1em 0;
  padding: 0;
}
.bundle-thumbs li {
  min-width: 0;
}
.bundle-thumb {
  position: relative;
  display: block;
  width: 100%;
  aspect-ratio: 1 / 1;
  padding: 0;
  border: none;
  overflow: hidden;
  background: var(--grey);
  color: var(--color);
  box-shadow: 0 0 0 1px var(--border-color);
  cursor: pointer;
  text-align: left;
}
.bundle-thumb:disabled {
  opacity: 0.45;
  cursor: default;
}
.bundle-thumb.is-selected {
  box-shadow: 0 0 0 3px var(--blue);
}
.bundle-thumb img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 50% 0;
}
.bundle-thumb-alt {
  display: grid;
  position: absolute;
  inset: 0;
  align-items: center;
  justify-content: center;
  padding: 0.5em;
  font-size: 0.75em;
  text-align: center;
}
.bundle-thumb-check {
  display: flex;
  position: absolute;
  right: 0.25rem;
  bottom: 0.25rem;
  z-index: 1;
  align-items: center;
  justify-content: center;
  width: 1.5em;
  height: 1.5em;
  border-radius: 50%;
  background: var(--green);
  color: #fff;
}
.bundle-thumb-title {
  position: absolute;
  top: 0;
  left: 0;
  z-index: 1;
  width: 100%;
  overflow: hidden;
  padding: 0.5em 1em;
  background: rgba(0, 0, 0, 0.65);
  color: #fff;
  font-size: 0.75em;
  text-align: left;
  white-space: nowrap;
  text-overflow: ellipsis;
}
.bundle-selected-list {
  list-style: none;
  display: grid;
  grid-template-columns: minmax(0, 1fr) auto auto;
  margin: 1rem 0;
  padding: 0;
  border-top: 1px solid var(--border-color);
}
.bundle-selected-list li {
  display: grid;
  grid-column: span 3;
  grid-template-columns: subgrid;
  align-items: center;
  gap: 0.75rem;
  padding: .25rem 0;
  font-size: 0.875rem;
  white-space: nowrap;
  border-bottom: 1px solid var(--border-color);
}
.bundle-selected-title {
  min-width: 0;
  overflow: hidden;
  text-overflow: ellipsis;
}
.bundle-selected-list .with-unit {
  gap: 0.5em;
  padding-right: 0;
}
.bundle-selected-list input[type="number"] {
  width: 4em;
  padding: 0.25em 0.5em;
  border-radius: 0.25em;
  box-shadow: 0 0 0 1px var(--border-color) inset;
  background: var(--grey2);
  text-align: right;
}
.bundle-selected-list input.bundle-item-number {
  width: 3em;
}
.bundle-stock-mode {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
  margin: 1rem 0;
  font-size: 0.875rem;
}
.bundle-stock-mode input[type="radio"] {
  --size: 1.25em;
  display: flex;
  align-items: center;
  justify-content: center;
  appearance: none;
  cursor: pointer;
  width: var(--size);
  height: var(--size);
  margin: 0;
  padding: 0;
  border: none;
  border-radius: 50%;
  box-shadow: 0 0 0 1px var(--border-color) inset;
  background: var(--grey2);
  font-size: 1em;
  transition: box-shadow 0.3s;
}
.bundle-stock-mode input[type="radio"]::before {
  display: block;
  width: calc(var(--size) * 0.55);
  aspect-ratio: 1;
  border-radius: 50%;
  background: var(--blue);
  scale: 0;
  transition: scale 0.2s;
  content: "";
}
.bundle-stock-mode input[type="radio"]:checked {
  box-shadow: 0 0 0 1px var(--blue) inset;
}
.bundle-stock-mode input[type="radio"]:checked::before {
  scale: 1;
}
.bundle-stock-mode input[type="radio"]:disabled {
  opacity: 0.25;
  cursor: default;
}
.bundle-image-row {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex-wrap: wrap;
  margin: 1rem 0;
  font-size: 0.875rem;
}
.buttons-area {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  margin-top: 1.5rem;
}
.btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5em;
  width: fit-content;
  padding: 0.25em 1em;
  border: none;
  border-radius: 0.25em;
  background: var(--green);
  color: #fff;
  text-align: center;
  cursor: pointer;
}
.btn-cancel {
  background: var(--red);
}
</style>
