# Skill: progress-report

Generate an HTML progress report from PROGRESS.md with timestamp.

## When to invoke

- End of a planning session
- After completing a slice
- When stakeholder needs a status update
- Before archiving current state

## Inputs

- `docs/PROGRESS.md` — current progress state
- `docs/DECISIONS.md` — resolved decisions (optional, for context)

## Outputs

- `reports/progress-YYYY-MM-DD-HHmmss.html` — timestamped HTML report

## Procedure

### Step 1: Read current state

```
Read docs/PROGRESS.md
Extract:
  - Current phase and slice
  - Plan status summary
  - Completed items
  - In-progress items
  - Blocking decisions
  - Risk summary
  - Slice completion tracker
```

### Step 2: Generate HTML report

Create `reports/progress-{timestamp}.html` with:

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Workflow Platform — Progress Report</title>
  <style>
    :root {
      --bg: #0d1117;
      --surface: #161b22;
      --border: #30363d;
      --text: #c9d1d9;
      --text-muted: #8b949e;
      --accent: #58a6ff;
      --success: #3fb950;
      --warning: #d29922;
      --danger: #f85149;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      padding: 2rem;
      max-width: 1200px;
      margin: 0 auto;
    }
    h1 { color: var(--accent); margin-bottom: 0.5rem; }
    h2 { color: var(--text); margin: 2rem 0 1rem; border-bottom: 1px solid var(--border); padding-bottom: 0.5rem; }
    h3 { color: var(--text-muted); margin: 1.5rem 0 0.75rem; font-size: 1rem; }
    .timestamp { color: var(--text-muted); font-size: 0.875rem; margin-bottom: 2rem; }
    .status-badge {
      display: inline-block;
      padding: 0.25rem 0.75rem;
      border-radius: 1rem;
      font-size: 0.75rem;
      font-weight: 600;
      text-transform: uppercase;
    }
    .status-draft { background: var(--warning); color: #000; }
    .status-active { background: var(--accent); color: #000; }
    .status-complete { background: var(--success); color: #000; }
    .status-blocked { background: var(--danger); color: #fff; }
    table {
      width: 100%;
      border-collapse: collapse;
      margin: 1rem 0;
      font-size: 0.875rem;
    }
    th, td {
      padding: 0.75rem;
      text-align: left;
      border-bottom: 1px solid var(--border);
    }
    th { color: var(--text-muted); font-weight: 500; }
    .risk-high { color: var(--danger); font-weight: 600; }
    .risk-medium { color: var(--warning); }
    .risk-low { color: var(--success); }
    .phase-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1.5rem;
      margin: 1rem 0;
    }
    .phase-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 1rem;
    }
    .phase-title { font-size: 1.125rem; font-weight: 600; }
    .progress-bar {
      height: 8px;
      background: var(--border);
      border-radius: 4px;
      overflow: hidden;
      margin: 0.5rem 0;
    }
    .progress-fill {
      height: 100%;
      background: var(--success);
      transition: width 0.3s;
    }
    .decision-pending { color: var(--warning); }
    .decision-resolved { color: var(--success); }
    .summary-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin: 1rem 0;
    }
    .summary-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 1rem;
      text-align: center;
    }
    .summary-value { font-size: 2rem; font-weight: 700; color: var(--accent); }
    .summary-label { color: var(--text-muted); font-size: 0.75rem; text-transform: uppercase; }
    code {
      background: var(--surface);
      padding: 0.125rem 0.375rem;
      border-radius: 4px;
      font-size: 0.875em;
    }
    .footer {
      margin-top: 3rem;
      padding-top: 1rem;
      border-top: 1px solid var(--border);
      color: var(--text-muted);
      font-size: 0.75rem;
      text-align: center;
    }
  </style>
</head>
<body>
  <h1>Workflow Platform — Progress Report</h1>
  <p class="timestamp">Generated: {ISO_TIMESTAMP}</p>

  <!-- Summary Cards -->
  <div class="summary-grid">
    <div class="summary-card">
      <div class="summary-value">{TOTAL_SLICES}</div>
      <div class="summary-label">Total Slices</div>
    </div>
    <div class="summary-card">
      <div class="summary-value">{COMPLETED_SLICES}</div>
      <div class="summary-label">Completed</div>
    </div>
    <div class="summary-card">
      <div class="summary-value">{IN_PROGRESS_SLICES}</div>
      <div class="summary-label">In Progress</div>
    </div>
    <div class="summary-card">
      <div class="summary-value">{BLOCKING_DECISIONS}</div>
      <div class="summary-label">Blocking Decisions</div>
    </div>
  </div>

  <!-- Current Status -->
  <h2>Current Status</h2>
  <p><strong>Phase:</strong> {CURRENT_PHASE}</p>
  <p><strong>Current Slice:</strong> {CURRENT_SLICE}</p>

  <!-- Plan Status -->
  <h2>Plan Status</h2>
  <table>
    <thead>
      <tr>
        <th>Plan</th>
        <th>Status</th>
        <th>Slices</th>
        <th>Dependencies</th>
      </tr>
    </thead>
    <tbody>
      <!-- One row per plan -->
    </tbody>
  </table>

  <!-- Build Phases -->
  <h2>Build Phases</h2>
  <!-- One phase-card per phase with slice table -->

  <!-- Risk Summary -->
  <h2>Risk Summary</h2>
  <table>
    <thead>
      <tr>
        <th>Risk Level</th>
        <th>Slices</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="risk-high">High</td>
        <td>{HIGH_RISK_SLICES}</td>
      </tr>
      <tr>
        <td class="risk-medium">Medium-High</td>
        <td>{MEDIUM_HIGH_RISK_SLICES}</td>
      </tr>
      <tr>
        <td class="risk-medium">Medium</td>
        <td>{MEDIUM_RISK_SLICES}</td>
      </tr>
      <tr>
        <td class="risk-low">Low</td>
        <td>{LOW_RISK_SLICES}</td>
      </tr>
    </tbody>
  </table>

  <!-- Blocking Decisions -->
  <h2>Blocking Decisions</h2>
  <table>
    <thead>
      <tr>
        <th>Decision</th>
        <th>Question</th>
        <th>Recommendation</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <!-- One row per pending decision -->
    </tbody>
  </table>

  <!-- Slice Tracker -->
  <h2>Slice Completion Tracker</h2>
  <table>
    <thead>
      <tr>
        <th>Slice</th>
        <th>Status</th>
        <th>Started</th>
        <th>Completed</th>
        <th>Notes</th>
      </tr>
    </thead>
    <tbody>
      <!-- One row per slice -->
    </tbody>
  </table>

  <div class="footer">
    Generated by progress-report skill • Workflow Platform Project
  </div>
</body>
</html>
```

### Step 3: Populate template

Replace placeholders with actual values from PROGRESS.md:

| Placeholder | Source |
|-------------|--------|
| `{ISO_TIMESTAMP}` | Current ISO 8601 timestamp |
| `{TOTAL_SLICES}` | Count all slices (44) |
| `{COMPLETED_SLICES}` | Count slices with status "Complete" |
| `{IN_PROGRESS_SLICES}` | Count slices with status "In progress" |
| `{BLOCKING_DECISIONS}` | Count pending decisions |
| `{CURRENT_PHASE}` | From "Current Status" section |
| `{CURRENT_SLICE}` | From "Current Status" section |
| `{HIGH_RISK_SLICES}` | From Risk Summary table |
| `{MEDIUM_HIGH_RISK_SLICES}` | From Risk Summary table |
| `{MEDIUM_RISK_SLICES}` | From Risk Summary table |
| `{LOW_RISK_SLICES}` | From Risk Summary table |

### Step 4: Generate phase cards

For each phase in PROGRESS.md, generate:

```html
<div class="phase-card">
  <div class="phase-header">
    <span class="phase-title">Phase {N}: {NAME}</span>
    <span class="status-badge status-{STATUS}">{STATUS}</span>
  </div>
  <p>{PHASE_DELIVERABLE}</p>
  <div class="progress-bar">
    <div class="progress-fill" style="width: {PERCENT}%"></div>
  </div>
  <table>
    <thead>
      <tr>
        <th>#</th>
        <th>Slice</th>
        <th>Goal</th>
        <th>Risk</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <!-- One row per slice in phase -->
    </tbody>
  </table>
</div>
```

### Step 5: Write report file

```bash
mkdir -p reports
# Write HTML to reports/progress-YYYY-MM-DD-HHmmss.html
```

### Step 6: Report completion

Output:
```
Progress report generated: reports/progress-{timestamp}.html
- Total slices: {N}
- Completed: {N}
- In progress: {N}
- Blocking decisions: {N}
```

## Example invocation

```
run the progress-report skill
```

## Notes

- Reports are immutable snapshots — never edit a generated report
- Old reports serve as historical archive
- Consider adding `.gitignore` entry for `reports/` if reports are local-only
- HTML is self-contained (no external dependencies) for portability