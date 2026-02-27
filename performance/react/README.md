# Performance Demo (React)

This project hosts the Performance demo built with the Vite React template listed on the Awesome Vite templates page.

## Getting started

1. `npm install`
2. `npm run dev`

## Build & preview

- `npm run build`
- `npm run preview`

## AG Grid + Integrated Charts flow (generic React implementation)

Use this Mermaid flow chart to understand the typical setup and runtime flow when building AG Grid + AG Charts in React.

```mermaid
flowchart TD
    A[Create React page/component] --> B[Import AG Grid + AG Charts modules]
    B --> C[Register modules incl. IntegratedChartsModule.with AgChartsEnterpriseModule]
    C --> D[Define columnDefs / defaultColDef / rowData]
    D --> E[Enable chart features in grid options]
    E --> F[Render <AgGridReact />]

    F --> G[User selects cell range]
    G --> H{Chart trigger}
    H -->|Context menu: Chart Range| I[AG Grid creates chart model]
    H -->|API call: createRangeChart| I

    I --> J[AG Charts renders chart from selected rows/columns]
    J --> K[Chart updates when data/range/config changes]
    K --> L[Optional: apply chartThemeOverrides + chartThemes]

    L --> M[User exports, filters, pivots, edits data]
    M --> K
```

### Generic implementation checklist

1. Import `IntegratedChartsModule` from `ag-grid-enterprise` and compose it with `AgChartsEnterpriseModule`.
2. Add `enableCharts: true` in grid options (or pass `enableCharts` prop).
3. Set `chartThemeOverrides` and `chartThemes` when you need custom chart styling.
4. Ensure columns used for charting have suitable `chartDataType` values (`category`, `series`, etc.) when needed.
5. Let users create charts from the range-selection context menu or through the Grid API.

### Where this appears in this demo

- Modules are composed with `IntegratedChartsModule.with(AgChartsEnterpriseModule)`.
- Charting is enabled through `enableCharts: true`.
- Theme customization is wired through `chartThemeOverrides` and `chartThemes`.

See `src/PerformanceExample.tsx` and `src/config/chartOverrides.ts` for the concrete implementation.
