# Getting Started with LombokCharts

## Installation

### npm
\`\`\`bash
npm install lombok-charts
\`\`\`

### pnpm
\`\`\`bash
pnpm add lombok-charts
\`\`\`

### yarn
\`\`\`bash
yarn add lombok-charts
\`\`\`

## Quick Start

### Basic Usage

\`\`\`javascript
import { chart } from 'lombok-charts';

chart('#app', {
  data: [
    { label: 'Q1', value: 120 },
    { label: 'Q2', value: 200 },
    { label: 'Q3', value: 150 },
    { label: 'Q4', value: 280 },
  ],
  mark: 'bar',
  title: 'Quarterly Revenue',
});
\`\`\`

### Via CDN (no build step)

\`\`\`html
<script src="https://cdn.jsdelivr.net/npm/lombok-charts/dist/lombok-charts.umd.min.js"></script>
<script>
  LombokCharts.chart('#app', {
    data: [{ label: 'A', value: 10 }],
    mark: 'bar'
  });
</script>
\`\`\`
