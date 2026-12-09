<template>
  <label
    ><i-octicon-upload-16 /> CSVインポート
    <input type="file" accept="text/csv" @change="importCSV"
      ref="fileInput"
    />
  </label>
</template>

<script setup lang="ts">
import { useTemplateRef } from "vue";
import Papa from "papaparse";
import type { ParseResult } from "papaparse";
import { DEFAULT_ROW } from "@/const/default";
import { CSV_HEADER } from "@/const/csv";
import { normalizeBundleItems } from "@/utils/productHelper";
import { sanitizeDate } from "@/utils/dateHelper";
import { gtmTrackEvent, gtmTrackError } from "@/utils/gtm.ts";

const fileInput = useTemplateRef("fileInput");

const emit = defineEmits<{
  (e: "import", data: (typeof DEFAULT_ROW)[]): void;
}>();

const importCSV = (event: Event) => {
  try {
    const file = (event.target as HTMLInputElement).files?.[0];
    if (file) {
      Papa.parse(file, {
        header: true,
        skipEmptyLines: true,
        complete: (results: ParseResult<any>) => {
          const importData = results.data.map((row: any, index: number) => {
            const convertedRow: any = { terms: {} as { category?: string[]; genre?: string[] } };

            for (const [key, value] of Object.entries(row)) {
              const newKey = CSV_HEADER[key as keyof typeof CSV_HEADER];
              if (newKey === "category" || newKey === "genre") {
                const stringValue = String(value || '');
                convertedRow.terms[newKey] = stringValue
                  .split(",")
                  .map((item: string) => item.trim())
                  .filter((item: string) => item !== "");
              } else if (
                newKey === "infiniteStock" ||
                newKey === "hidden" ||
                newKey === "r18" ||
                newKey === "imageManual"
              ) {
                convertedRow[newKey] = value == 0 ? false : true;
              } else if (newKey === "bundleItems") {
                // セット構成はJSON文字列で読み込む
                try {
                  convertedRow.bundleItems = normalizeBundleItems(
                    JSON.parse(String(value || "")),
                  );
                } catch {
                  convertedRow.bundleItems = [];
                }
              } else if (newKey === "stockMode") {
                convertedRow.stockMode =
                  value === "components"
                    ? "components"
                    : value === "self"
                      ? "self"
                      : null;
              } else if (newKey === "pubdate") {
                convertedRow[newKey] = sanitizeDate(value as string);
              } else {
                const stringValue = String(value || '');
                if (isFinite(Number(stringValue)) && stringValue !== '') {
                  convertedRow[newKey] = Number(stringValue);
                } else {
                  convertedRow[newKey] = stringValue.trim();
                }
              }
            }

            return {
              ...DEFAULT_ROW,
              ...convertedRow,
              key: index,
              sortOrder: index,
              bundleItems: normalizeBundleItems(convertedRow.bundleItems),
            };
          });
          emit("import", importData);
          gtmTrackEvent("import_csv");
        },
      });
    }
  } catch (error) {
    console.error(error);
    gtmTrackError("import_csv");
    alert("CSVのインポートに失敗しました。");
  } finally {
    (fileInput.value as HTMLInputElement).value = "";
  }
};
</script>
