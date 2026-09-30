# Getting Started with LombokCharts

## Installation

### npm
\`\`\`bash
npm install lombokcharts
\`\`\`

### pnpm
\`\`\`bash
pnpm add lombokcharts
\`\`\`

### yarn
\`\`\`bash
yarn add lombokcharts
\`\`\`

## Quick Start

### Basic Usage

\`\`\`javascript
import { chart } from 'lombokcharts';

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
<script src="https://cdn.jsdelivr.net/npm/lombokcharts/dist/lombok-charts.umd.min.js"></script>
<script>
  LombokCharts.chart('#app', {
    data: [{ label: 'A', value: 10 }],
    mark: 'bar'
  });
</script>
\`\`\`
