# AgentHub Admin Panel — Specification Document

**Version:** 1.0  
**Date:** May 2026  
**Audience:** Frontend developers, product team  
**Status:** Ready for implementation

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Technical Stack & Constraints](#technical-stack--constraints)
3. [Visual & Interaction Design](#visual--interaction-design)
4. [Layout Architecture](#layout-architecture)
5. [Section Specifications](#section-specifications)
6. [Data Models & Sample Data](#data-models--sample-data)
7. [Global Interactions & Patterns](#global-interactions--patterns)
8. [Implementation Checklist](#implementation-checklist)

---

## Project Overview

### Product Description
AgentHub is an internal SaaS platform for managing intelligent agents, skills, rentals, and system health. The admin panel is a visual prototype for the platform's operations dashboard, designed for an admin user who manages users, monitors agent performance, and oversees contracts and error resolution.

### Admin User
The admin user is a product operations manager or platform administrator responsible for:
- reviewing platform metrics and agent health
- managing user accounts and agent access
- auditing skill usage and contract status
- triaging system errors and resolving issues

### Goals
- Provide at-a-glance visibility into platform health and performance
- Enable rapid user and agent management actions
- Communicate complex rental contracts and skill configurations clearly
- Support accessible, responsive design

### Scope
- **Desktop-first design** (minimum 1024px width; mobile optimization out of scope for v1)
- **Fully hardcoded data** (no API calls; all sample data embedded in HTML)
- **Single-page layout** with navigation sidebar; sections switchable without page reload
- **Light / Dark mode toggle** using Tailwind CSS `dark:` utilities
- **Modals for detail views and confirmations** (no separate pages)
- **No authentication required** (assume user is already logged in)

---

## Technical Stack & Constraints

### Frontend Stack
- **HTML5** — semantic markup, no JSX or compiled templates
- **Tailwind CSS v4** — via official CDN (`@tailwindcss/browser`)
- **Vanilla JavaScript** — for interactivity (modals, dropdowns, mode toggle, expand/collapse)
- **No build tools, no npm, no frameworks**

### Browser Compatibility
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+

### Deliverables
- Single file: `admin-panel.html` (contains all HTML, CSS, and JavaScript)
- Runs via `python3 server.py` on `http://localhost:3000`

### Hardcoded Data
- All user records, agents, skills, contracts, and error logs must be embedded as JavaScript objects within `<script>` tags
- Data is immutable in the prototype (no actual create/update operations)
- Delete actions and form submissions move to modals with confirmation messages (no state persistence)

---

## Visual & Interaction Design

### Design System

#### Color Palette
- **Primary**: Tailwind `blue-600` (actions, links, active states)
- **Success**: Tailwind `green-600` (active agents, resolved errors)
- **Warning**: Tailwind `amber-500` (inactive agents, pending errors)
- **Danger**: Tailwind `red-600` (failing agents, critical errors)
- **Neutral Light**: `gray-50` (backgrounds, light mode)
- **Neutral Dark**: `gray-900` (backgrounds, dark mode)

#### Typography
- **Font**: System stack: `-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`
- **Headings**: Tailwind `font-bold`, sizes `text-2xl` (page titles), `text-lg` (section headers)
- **Body**: Tailwind `font-normal`, `text-sm` to `text-base`
- **Small text** (labels, hints): `text-xs`, `text-gray-500`

#### Spacing
- Use Tailwind spacing scale: `p-4`, `m-6`, `gap-4` (consistency via spacing units)
- Cards and containers: `p-6` padding or `p-4` for dense layouts
- Top bar height: `h-16` (64px)
- Sidebar width: `w-64` (256px)

#### Shadows & Borders
- Card shadow: `shadow-sm` (subtle, light card surfaces)
- Modal shadow: `shadow-lg` (overlay emphasis)
- Borders: `border` with `border-gray-200` (light mode) / `border-gray-700` (dark mode)

#### Dark Mode
- All color utilities use `dark:` prefix for theme switching
- Applied at the root document level via a `data-theme="dark"` attribute on `<html>`
- Button in top bar toggles this attribute
- Tailwind automatically applies `dark:` variants when `dark:` className is present

### Interactive Elements

#### Buttons
- **Primary**: `bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded`
- **Secondary**: `bg-gray-200 dark:bg-gray-700 hover:bg-gray-300 dark:hover:bg-gray-600 text-gray-900 dark:text-gray-100 px-4 py-2 rounded`
- **Danger**: `bg-red-600 hover:bg-red-700 text-white px-4 py-2 rounded`
- **Disabled**: `opacity-50 cursor-not-allowed`

#### Action Dropdowns (⋮ Menu)
- Triggered by a vertical ellipsis button (`⋮` or `...`)
- Uses CSS and JavaScript to show/hide a positioned menu
- Contains 2–3 actions (e.g., "View detail", "Delete", "Configure")
- Clicking an action closes the menu; clicking outside also closes it
- Positioned absolutely relative to the button

#### Modals
- Full-screen overlay with semi-transparent dark backdrop
- Centered white card (light mode) or dark gray card (dark mode)
- Contains title, content area, and action buttons
- Close button (✕) in top-right corner
- Closes via close button, "Cancel" button, or clicking the backdrop
- Built with `position: fixed`, `z-index` strategy; no external modal library

#### Tables
- Light striped rows: `bg-white` (odd rows) / `bg-gray-50` (even rows) in light mode
- Dark striped rows: `bg-gray-800` / `bg-gray-900` in dark mode
- Header row: `bg-gray-100` (light) / `bg-gray-700` (dark), `font-bold`
- Border: `border-b border-gray-200` (light) / `border-gray-700` (dark)
- Hover effect on rows (if clickable): subtle background change

#### Badges & Status Indicators
- **Active**: `bg-green-100 text-green-800` (light) or `bg-green-900 text-green-200` (dark)
- **Inactive**: `bg-amber-100 text-amber-800` (light) or `bg-amber-900 text-amber-200` (dark)
- **Failing**: `bg-red-100 text-red-800` (light) or `bg-red-900 text-red-200` (dark)
- **Pending / Error**: `bg-orange-100 text-orange-800` (light) or `bg-orange-900 text-orange-200` (dark)
- Format: `inline-block px-2 py-1 rounded text-xs font-semibold`

#### Expandable Lists
- Controlled by a disclosure triangle or chevron (▶️ → ▼)
- On click, smoothly reveal nested list (use CSS transitions or JavaScript)
- Nested items indented and styled distinctly

---

## Layout Architecture

### Overall Structure

```
┌─────────────────────────────────────────┐
│  TOP BAR (h-16)                 [🌙 Mode]   │
├──────────┬──────────────────────────────┤
│          │                              │
│ SIDEBAR  │      MAIN CONTENT AREA       │
│ (w-64)   │     (flex-grow)              │
│          │    [Dashboard / User / ...]  │
│          │                              │
│          │                              │
└──────────┴──────────────────────────────┘
```

### Top Bar (Persistent)
- Fixed at top of screen, full width
- Height: `h-16`
- Background: `bg-white dark:bg-gray-800`, border-bottom
- Contains:
  - **Left**: Logo or "AgentHub Admin" text (optional)
  - **Right**: Dark mode toggle button (moon icon when light, sun icon when dark)
- Uses flexbox to align items

### Sidebar Navigation (Persistent)
- Fixed on left, spans full height (below top bar)
- Width: `w-64`
- Background: `bg-gray-50 dark:bg-gray-900`
- Scrollable if content exceeds viewport
- Contains:
  - **Logo / branding** at top (optional, can be dashboard icon)
  - **Navigation links** (6 total, one per section)
  - Each link has an icon + label
  - Active link is highlighted: `bg-blue-600 text-white`
  - Non-active links: `text-gray-700 dark:text-gray-300 hover:bg-gray-100 dark:hover:bg-gray-800`

### Main Content Area
- Fills remaining space (full width minus sidebar, full height minus top bar)
- Scrollable vertically if content exceeds viewport
- Padding: `p-8` (outer frame), with internal sections using `p-6` for cards

### Section Container Template
All six sections follow this layout pattern:
```
┌─────────────────────┐
│ Section Title       │
│ (h2, font-bold)     │
├─────────────────────┤
│                     │
│  [Content: table,   │
│   cards, etc.]      │
│                     │
└─────────────────────┘
```

---

## Section Specifications

### 1. Dashboard

#### Purpose
Provide executive-level summary of platform health and activity.

#### Layout
- **Metric Cards Row 1** (4 cards in a row, responsive):
  1. Total Revenue (This Month)
  2. Discount & Coupon Losses
  3. Active Agents (across all clients)
  4. Agents Flagged as Failing

- **Chart Placeholder Row** (below cards):
  - A large placeholder area for a "Weekly Activity Chart"
  - Text or simple graphic indicating "Chart placeholder — replace with real chart library"
  - Dimensions: full width, ~300px height
  - Background: `bg-gray-100 dark:bg-gray-700`, dashed border

#### Metric Card Template
```
┌────────────────────────┐
│ [Card Label]           │
│ [Large Number] [Icon]  │
│ [Optional: trend]      │
└────────────────────────┘
```

- Card styling: `bg-white dark:bg-gray-800`, `shadow-sm`, `rounded`, `p-6`
- Label: `text-xs text-gray-600 dark:text-gray-400 font-semibold uppercase`
- Number: `text-3xl font-bold text-gray-900 dark:text-white`
- Icon: optional, 24×24px, positioned top-right or inline
- Trend indicator (optional): e.g., "↑ 12% from last month" in green or red
- Sample metrics:
  - **Total Revenue (This Month)**: `$47,250.00`
  - **Discount & Coupon Losses**: `$3,120.50`
  - **Active Agents**: `145`
  - **Agents Flagged as Failing**: `8`

#### Chart Placeholder
- Full-width container
- Background: `bg-gradient-to-b from-gray-100 to-gray-50` (light) or `from-gray-700 to-gray-800` (dark)
- Border: `border-2 border-dashed border-gray-300` (light) or `border-gray-600` (dark)
- Content: centered text "📊 Weekly Activity Chart (Placeholder)" or similar
- Height: approximately `300px`
- Flex-centered content

---

### 2. User Management

#### Purpose
View, search, and manage all registered users.

#### Layout
- **Header**: "User Management" title
- **Action area**: optional search/filter controls (can be placeholder inputs; no real filtering needed)
- **Table**: full width, sortable columns (optional; sorting can be visual only, no actual resorting)

#### Table Schema

| Column | Type | Notes |
|---|---|---|
| Name | Text | User's full name |
| Email | Text | User's email address |
| Plan | Badge | "Professional", "Enterprise", "Starter" (color-coded or plain text) |
| Status | Badge | "Active", "Suspended", "Pending" |
| Actions | Dropdown | ⋮ menu with: "View detail", "Delete" |

#### Sample Data (minimum 8 rows)
```javascript
[
  { id: 1, name: "Alice Johnson", email: "alice@company.com", plan: "Enterprise", status: "Active" },
  { id: 2, name: "Bob Smith", email: "bob@startup.io", plan: "Professional", status: "Active" },
  { id: 3, name: "Carol Davis", email: "carol@bigcorp.com", plan: "Enterprise", status: "Active" },
  { id: 4, name: "David Lee", email: "dave@smallbiz.net", plan: "Starter", status: "Suspended" },
  // ... more rows
]
```

#### Action Dropdown Options
1. **"View detail"** → Opens modal with full user record:
   - Name, Email, Plan, Status
   - Registration date
   - Total agents rented
   - Total contracts
   - Contact phone (optional)
   - Notes (optional)
   - Modal has "Close" button

2. **"Delete"** → Opens confirmation modal:
   - "Are you sure you want to delete this user?"
   - Buttons: "Cancel", "Delete"
   - On "Delete": show success message, close modal (don't actually remove from table; this is a prototype)

---

### 3. Agent Management

#### Purpose
Manage all registered agents and their configurations.

#### Layout
- **Header**: "Agent Management" title
- **List of agent rows** (similar to table, but with expandable nested skills section)

#### Agent Row Template
```
┌────────────────────────────────────────────────┐
│  ▶ [Agent Name]  │  [Owner]  │  [Status]  │ ⋮ │
│                                                │
│  Expanded Skills (hidden by default):        │
│  • Skill 1 · Skill 2 · Skill 3               │
│                                                │
└────────────────────────────────────────────────┘
```

#### Row Columns
- **Expand Control**: small chevron (▶ / ▼) to toggle skills list; clickable on entire row or just chevron
- **Agent Name**: `font-semibold`
- **Owner**: the name/email of the user who "owns" or rented this agent
- **Status**: badge with color (green for "active", amber for "inactive", red for "failing")
- **Actions**: ⋮ dropdown menu

#### Skills List (Nested, Expandable)
- Hidden by default; appears below the agent row when chevron is clicked
- Format: comma-separated or bullet list (e.g., "• Web Browser · PDF Reader · Calendar Manager")
- Smooth transition/animation on expand/collapse (CSS or JavaScript)
- Indented or visually distinct from the agent row

#### Sample Data (minimum 6 agents)
```javascript
[
  {
    id: 101,
    name: "Customer Support Bot",
    owner: "Alice Johnson",
    status: "active",
    skills: ["Web Browser", "Email Integration", "Knowledge Base Search"]
  },
  {
    id: 102,
    name: "Scheduling Assistant",
    owner: "Bob Smith",
    status: "active",
    skills: ["Calendar Manager", "Email Integration", "Natural Language Processing"]
  },
  {
    id: 103,
    name: "Data Analyzer",
    owner: "Carol Davis",
    status: "failing",
    skills: ["PDF Reader", "SQL Connector", "Data Visualization"]
  },
  // ... more agents
]
```

#### Action Dropdown Options
1. **"Configure"** → Opens modal showing:
   - Agent name
   - System prompt (e.g., "You are a helpful customer support agent...")
   - Current skills (list with checkboxes, disabled; visual reference only)
   - Button: "Close"

2. **"Delete"** → Opens confirmation modal (same pattern as User Management)

---

### 4. Skills

#### Purpose
Display the catalog of available skills and their adoption across agents.

#### Layout
- **Intro text**: brief paragraph explaining what a "skill" is (1–2 sentences)
  - Example: "Skills are predefined capabilities that can be attached to agents. Each skill represents a specific ability, such as browsing the web or reading documents, and can be used by multiple agents simultaneously."
- **Skill grid or list**: display all available skills

#### Skill Card Template
```
┌─────────────────────────┐
│ [Skill Icon]            │
│ [Skill Name]            │
│ [Short Description]     │
│ Agents: [Count]         │
│ [⋮ Actions]            │
└─────────────────────────┘
```

- Layout: grid of cards (3–4 columns on desktop, responsive)
- Background: `bg-white dark:bg-gray-800`, `shadow-sm`, `rounded`, `p-6`
- **Icon**: 32×32px, optional, placed at top
- **Name**: `font-bold text-lg`
- **Description**: `text-sm text-gray-600 dark:text-gray-400`, 2–3 lines max
- **Agent count**: `text-xs font-semibold`, e.g., "Used by 12 agents"
- **Actions**: ⋮ dropdown or buttons in footer

#### Sample Data (minimum 8 skills)
```javascript
[
  { id: "web_browser", name: "Web Browser", description: "Browse and extract data from websites.", agentCount: 34 },
  { id: "pdf_reader", name: "PDF Reader", description: "Parse and analyze PDF documents.", agentCount: 28 },
  { id: "email", name: "Email Integration", description: "Send and receive emails.", agentCount: 41 },
  { id: "calendar", name: "Calendar Manager", description: "Schedule meetings and manage events.", agentCount: 19 },
  { id: "sql", name: "SQL Connector", description: "Query and manipulate relational databases.", agentCount: 15 },
  { id: "nlp", name: "Natural Language Processing", description: "Understand and generate human language.", agentCount: 37 },
  { id: "slack", name: "Slack Integration", description: "Send messages and manage channels.", agentCount: 22 },
  { id: "data_viz", name: "Data Visualization", description: "Generate charts and graphs.", agentCount: 9 },
  // ... more skills
]
```

#### Action Dropdown Options
1. **"View detail"** → Opens modal with:
   - Skill name
   - Full description
   - List of agents using this skill (names and links, or just text)
   - Creation date (optional)
   - Button: "Close"

2. **"Delete"** → Opens confirmation modal

---

### 5. Agent Contracts

#### Purpose
View all active and historical rental contracts for agents.

#### Layout
- **Header**: "Agent Contracts" title
- **Optional filter**: buttons or tabs to show "Active", "Expired", "All" (visual only; no real filtering required)
- **Table**: full width

#### Table Schema

| Column | Type | Notes |
|---|---|---|
| Client | Text | Name of the client/user renting the agent |
| Agent | Text | Name of the rented agent |
| Contracted Skills | Badge List | Comma-separated or as color-coded badges |
| Start Date | Text | Contract start date (MM/DD/YYYY) |
| End Date | Text | Contract end date (MM/DD/YYYY), or "Active" if ongoing |
| Total Amount Paid | Currency | e.g., "$5,250.00" |
| Actions | Dropdown | ⋮ menu with "View detail", "Delete", or "Renew" (optional) |

#### Sample Data (minimum 6 contracts)
```javascript
[
  {
    id: 1001,
    client: "Alice Johnson",
    agent: "Customer Support Bot",
    skills: ["Web Browser", "Email Integration", "Knowledge Base Search"],
    startDate: "2026-01-15",
    endDate: "2026-06-15",
    totalPaid: 5250.00,
    skillPrices: { "Web Browser": 1500, "Email Integration": 2000, "Knowledge Base Search": 1750 }
  },
  {
    id: 1002,
    client: "Bob Smith",
    agent: "Scheduling Assistant",
    skills: ["Calendar Manager", "Email Integration"],
    startDate: "2026-02-01",
    endDate: null, // ongoing
    totalPaid: 3200.00,
    skillPrices: { "Calendar Manager": 2000, "Email Integration": 1200 }
  },
  // ... more contracts
]
```

#### Action Dropdown Options
1. **"View detail"** → Opens modal with:
   - Full contract info (client, agent, dates)
   - **Itemized skill pricing table**:
     | Skill | Price | Status |
     |---|---|---|
     | Web Browser | $1,500.00 | Active |
     | Email Integration | $2,000.00 | Active |
     | Knowledge Base Search | $1,750.00 | Active |
   - Total amount
   - Buttons: "Close"

2. **"Delete"** → Confirmation modal

3. **"Renew"** (optional) → Confirmation with new end date, similar to delete flow

---

### 6. Error Log

#### Purpose
Monitor and troubleshoot agent execution errors.

#### Layout
- **Header**: "Error Log" title
- **Optional severity filter** (visual only): buttons for "All", "Critical", "Warning", "Info"
- **List or table** of error entries

#### Error Row Template
```
┌──────────────────────────────────────────────────────────────┐
│ [Timestamp]  │ [Agent Name]  │ [Error Type Badge]  │  [Short Description]  │ ⋮ │
└──────────────────────────────────────────────────────────────┘
```

#### Table Schema

| Column | Type | Notes |
|---|---|---|
| Timestamp | Text | ISO format or human-readable (e.g., "May 8, 2026, 02:34 PM") |
| Agent | Text | Name of the agent that encountered the error |
| Error Type | Badge | "Timeout", "API Error", "Permission Denied", "Resource Not Found", etc.; color-coded by severity |
| Description | Text | Short, one-line summary of the error |
| Actions | Dropdown | ⋮ menu with "View detail", "Mark as resolved" |

#### Error Type & Color Mapping
- **Critical** (red): `bg-red-100 dark:bg-red-900`, red text
  - Examples: "Permission Denied", "System Failure"
- **Warning** (amber): `bg-amber-100 dark:bg-amber-900`
  - Examples: "Timeout", "Retry Exceeded"
- **Info** (blue): `bg-blue-100 dark:bg-blue-900`
  - Examples: "Rate Limited", "Maintenance Mode"
- **Error** (orange): `bg-orange-100 dark:bg-orange-900`
  - Examples: "API Error", "Connection Lost"

#### Sample Data (minimum 8 errors)
```javascript
[
  { id: 2001, timestamp: "2026-05-08T14:23:15Z", agent: "Customer Support Bot", errorType: "Timeout", severity: "warning", description: "Request exceeded 30s timeout on web browser skill." },
  { id: 2002, timestamp: "2026-05-08T13:45:22Z", agent: "Data Analyzer", errorType: "Permission Denied", severity: "critical", description: "Database user lacks SELECT permissions on target table." },
  { id: 2003, timestamp: "2026-05-08T12:10:05Z", agent: "Scheduling Assistant", errorType: "API Error", severity: "error", description: "Calendar API returned 500: Internal Server Error." },
  // ... more errors
]
```

#### Action Dropdown Options
1. **"View detail"** → Opens modal with:
   - Timestamp
   - Agent name
   - Error type & severity
   - Full error description/message
   - Full stack trace (if applicable; mock this as a block of monospaced text)
   - Recommended action (optional text)
   - Button: "Close"

2. **"Mark as resolved"** → 
   - Opens confirmation modal: "Mark this error as resolved?"
   - On confirm: show success message, remove from list (or show as "Resolved" state; prototype doesn't persist)

---

## Component Inventory

The prototype reuses the following UI components across sections:
- **Sidebar**: persistent navigation panel with section links and active link indicator
- **Metric Card**: small summary card with icon, label, value, and optional trend text
- **Action Dropdown**: vertical ellipsis menu with contextual actions for rows or cards
- **Modal**: overlay panel with title, body content, and action buttons for details and confirmations
- **Badge**: colored status pill for plans, statuses, error severity, and contract tags
- **Collapsible Skill List**: expandable list under agent rows showing skills and details
- **Dark Mode Toggle**: top-bar button that switches the document theme and updates UI colors

## Acceptance Criteria

1. The sidebar includes navigation links for all six sections and clearly highlights the active section.
2. Clicking a sidebar link switches sections without reloading the page and updates the active state.
3. The top bar contains a persistent dark mode toggle that updates the page theme.
4. The dashboard includes four metric cards and a full-width chart placeholder with dashed border.
5. The user management table includes a functional action dropdown with "View detail" and "Delete" options.
6. The user detail action opens a modal showing user information and can be closed by clicking the close icon or Cancel.
7. The agent management rows support expandable skill lists with a chevron toggle and reveal nested content.
8. Action dropdowns close when an option is clicked or when clicking outside the menu.
9. All modals can be dismissed with the close icon, Cancel button, or by clicking the backdrop.
10. The skills section displays a grid of skill cards with descriptions, agent counts, and action dropdowns.
11. The contracts section includes a table with itemized skill badges and a contract detail modal.
12. The error log section uses color-coded badges for severity and includes a modal for error details.

## Data Models & Sample Data

### Global Data Structure

All data is stored in a single `<script>` tag as a JavaScript object:

```javascript
const APP_DATA = {
  metrics: { /* Dashboard metrics */ },
  users: [ /* User records */ ],
  agents: [ /* Agent records */ ],
  skills: [ /* Skill catalog */ ],
  contracts: [ /* Contract records */ ],
  errors: [ /* Error log */ ]
};
```

### Sample Data Templates

#### Users Sample
```javascript
users: [
  { id: 1, name: "Alice Johnson", email: "alice@enterprise.com", plan: "Enterprise", status: "Active", registrationDate: "2025-01-10", totalAgents: 3, totalContracts: 5 },
  { id: 2, name: "Bob Smith", email: "bob@startup.io", plan: "Professional", status: "Active", registrationDate: "2025-03-15", totalAgents: 2, totalContracts: 3 },
  { id: 3, name: "Carol Davis", email: "carol@corp.com", plan: "Enterprise", status: "Active", registrationDate: "2025-02-20", totalAgents: 5, totalContracts: 8 },
  { id: 4, name: "David Lee", email: "david@small.net", plan: "Starter", status: "Suspended", registrationDate: "2025-04-05", totalAgents: 1, totalContracts: 1 },
  { id: 5, name: "Emma Wilson", email: "emma@tech.co", plan: "Professional", status: "Active", registrationDate: "2025-05-01", totalAgents: 2, totalContracts: 4 },
]
```

#### Agents Sample
```javascript
agents: [
  { id: 101, name: "Customer Support Bot", owner: "Alice Johnson", status: "active", skills: ["Web Browser", "Email Integration", "Knowledge Base Search"] },
  { id: 102, name: "Scheduling Assistant", owner: "Bob Smith", status: "active", skills: ["Calendar Manager", "Email Integration"] },
  { id: 103, name: "Data Analyzer", owner: "Carol Davis", status: "failing", skills: ["PDF Reader", "SQL Connector", "Data Visualization"] },
  { id: 104, name: "Email Campaign Manager", owner: "Alice Johnson", status: "active", skills: ["Email Integration", "Slack Integration"] },
  { id: 105, name: "Research Assistant", owner: "David Lee", status: "inactive", skills: ["Web Browser", "PDF Reader"] },
  { id: 106, name: "Meeting Coordinator", owner: "Emma Wilson", status: "active", skills: ["Calendar Manager", "Natural Language Processing"] },
]
```

#### Skills Sample
```javascript
skills: [
  { id: "web_browser", name: "Web Browser", description: "Browse and extract data from websites.", agentCount: 34 },
  { id: "pdf_reader", name: "PDF Reader", description: "Parse and analyze PDF documents.", agentCount: 28 },
  { id: "email", name: "Email Integration", description: "Send and receive emails.", agentCount: 41 },
  { id: "calendar", name: "Calendar Manager", description: "Schedule meetings and manage events.", agentCount: 19 },
  { id: "sql", name: "SQL Connector", description: "Query and manipulate relational databases.", agentCount: 15 },
  { id: "nlp", name: "Natural Language Processing", description: "Understand and generate human language.", agentCount: 37 },
  { id: "slack", name: "Slack Integration", description: "Send messages and manage channels.", agentCount: 22 },
  { id: "data_viz", name: "Data Visualization", description: "Generate charts and graphs.", agentCount: 9 },
]
```

#### Contracts Sample
```javascript
contracts: [
  {
    id: 1001,
    client: "Alice Johnson",
    agent: "Customer Support Bot",
    skills: ["Web Browser", "Email Integration", "Knowledge Base Search"],
    startDate: "2026-01-15",
    endDate: null,
    totalPaid: 5250.00,
    skillPrices: { "Web Browser": 1500, "Email Integration": 2000, "Knowledge Base Search": 1750 }
  },
  {
    id: 1002,
    client: "Bob Smith",
    agent: "Scheduling Assistant",
    skills: ["Calendar Manager", "Email Integration"],
    startDate: "2026-02-01",
    endDate: null,
    totalPaid: 3200.00,
    skillPrices: { "Calendar Manager": 2000, "Email Integration": 1200 }
  },
]
```

#### Errors Sample
```javascript
errors: [
  { id: 2001, timestamp: "2026-05-08T14:23:15Z", agent: "Customer Support Bot", errorType: "Timeout", severity: "warning", description: "Request exceeded 30s timeout on web browser skill.", stackTrace: "Error: Request timeout\n  at WebBrowserSkill.execute (line 45)\n  at Agent.runSkill (line 120)" },
  { id: 2002, timestamp: "2026-05-08T13:45:22Z", agent: "Data Analyzer", errorType: "Permission Denied", severity: "critical", description: "Database user lacks SELECT permissions on target table.", stackTrace: "Error: SQL Error: Access denied for user 'agent_user'@'%' to database 'prod_db'" },
]
```

---

## Global Interactions & Patterns

### Dark Mode Toggle
- **Button location**: top-right of top bar
- **Visual**: moon icon (🌙) when in light mode, sun icon (☀️) when in dark mode
- **Behavior**:
  - Clicking the button toggles a `data-theme="dark"` attribute on the `<html>` root element
  - Tailwind's `dark:` utilities immediately apply (no page reload)
  - Preference can be stored in `localStorage` under key `"theme"` (optional; not required for prototype)
- **Implementation**: vanilla JS event listener on button

### Modal Interaction Pattern
All modals follow this pattern:

1. **Trigger**: action dropdown option or button click
2. **Display**: 
   - Full-screen overlay (`fixed`, `inset-0`, `bg-black bg-opacity-50` or similar)
   - Centered modal card (`absolute`, `top-1/2`, `left-1/2`, `transform -translate-x-1/2 -translate-y-1/2`)
   - Modal has `z-index: 50` or higher
3. **Content**:
   - Title at top (`text-xl font-bold`)
   - Body content in middle (scrollable if tall)
   - Action buttons at bottom (primary and secondary)
4. **Close triggers**:
   - **Close button** (✕) in top-right corner
   - **Cancel or "Close" button** in footer
   - **Backdrop click** (clicking outside the modal)
5. **Implementation**: vanilla JS to show/hide modal by toggling `hidden` class or `display: none`

### Action Dropdown Menu Pattern
1. **Button**: vertical ellipsis (`⋮`) or three-line menu (`☰`)
2. **Menu container**: hidden by default
3. **Trigger**: clicking the button toggles menu visibility
4. **Position**: fixed or absolute, positioned below/beside the button
5. **Options**: list of clickable links or buttons
6. **Close triggers**:
   - Clicking an option (menu closes after action)
   - Clicking outside the menu (backdrop click)
   - Pressing Escape key (optional)
7. **Implementation**: vanilla JS with CSS classes to toggle visibility

### Expandable List Pattern (Agent Skills)
1. **Trigger**: clicking the row or a chevron icon (▶ / ▼)
2. **Behavior**: 
   - Closed state: chevron points right (▶), skills hidden
   - Open state: chevron points down (▼), skills revealed below the row
3. **Style**: nested content indented, slightly different background or border
4. **Animation** (optional): CSS transition on `max-height` or `opacity`
5. **Implementation**: vanilla JS to toggle `hidden` class or CSS class with max-height trick

### Form Submission & Confirmation
- When a user clicks "Delete", a confirmation modal appears
- Modal asks "Are you sure?" with two buttons: "Cancel", "Delete"
- On "Delete": show a brief success message or toast (optional for prototype)
- **No actual data deletion** in prototype (all data is hardcoded)
- Users can safely click "Delete" without consequences; it's just for show

### Navigation Section Switching
- Clicking a sidebar link should:
  1. Update the `active` highlight on the sidebar link
  2. Hide the current section content
  3. Show the selected section content (can use `hidden` class toggle or `display: none`)
  4. Scroll main content to top (optional)
- **No page reload** — all sections are in the DOM; JavaScript toggles visibility

---

## Implementation Checklist

- [ ] **File structure**: Create `admin-panel.html` in workspace root
- [ ] **HTML boilerplate**: DOCTYPE, meta tags, head/body structure
- [ ] **Tailwind CDN**: Include Tailwind CSS v4 via CDN in `<head>`
- [ ] **Data embedding**: Create `APP_DATA` object with all sample data
- [ ] **Top bar**: build with logo and dark mode toggle (fixed positioning)
- [ ] **Sidebar**: build with 6 navigation links (fixed positioning)
- [ ] **Main content**: build template for each of 6 sections
- [ ] **Dashboard section**:
  - [ ] 4 metric cards
  - [ ] Chart placeholder area
- [ ] **User Management section**:
  - [ ] Table with all columns
  - [ ] Action dropdown with "View detail" and "Delete"
  - [ ] Modals for detail view and delete confirmation
- [ ] **Agent Management section**:
  - [ ] Agent rows with status badges
  - [ ] Expandable skills list (with chevron/disclosure triangle)
  - [ ] Action dropdown with "Configure" and "Delete"
  - [ ] Modals for system prompt and delete confirmation
- [ ] **Skills section**:
  - [ ] Intro text explaining skills
  - [ ] Grid of skill cards
  - [ ] Agent count per skill
  - [ ] Action dropdown with "View detail" and "Delete"
  - [ ] Modals for detail and delete confirmation
- [ ] **Agent Contracts section**:
  - [ ] Table with all columns
  - [ ] Action dropdown with "View detail" and "Delete"
  - [ ] Detail modal with itemized skill pricing
  - [ ] Delete confirmation modal
- [ ] **Error Log section**:
  - [ ] Error rows with timestamp, agent, error type badge, description
  - [ ] Color-coded severity badges
  - [ ] Action dropdown with "View detail" and "Mark as resolved"
  - [ ] Modals for detail and resolve confirmation
- [ ] **Dark mode**:
  - [ ] Toggle button in top bar
  - [ ] `data-theme="dark"` on `<html>` root
  - [ ] All color utilities use `dark:` prefix
  - [ ] Test light and dark mode rendering
- [ ] **JavaScript**:
  - [ ] Section switching (sidebar navigation)
  - [ ] Modal open/close (all dropdowns and detail modals)
  - [ ] Backdrop click to close modals
  - [ ] Dark mode toggle
  - [ ] Expandable lists (agent skills)
  - [ ] Dropdown menu show/hide
- [ ] **Responsive (optional v1 scope)**:
  - [ ] Desktop (1024px+) fully implemented
  - [ ] Mobile support (if time permits)
- [ ] **Testing**:
  - [ ] Verify all sections load
  - [ ] Test modals open and close correctly
  - [ ] Test dark mode toggle works
  - [ ] Test section navigation works
  - [ ] Test expandable lists
  - [ ] Check for console errors

---

## Notes for Developers

1. **No backend calls**: This is a pure HTML/CSS/JS prototype. All data is in the `APP_DATA` object.
2. **No state persistence**: Deleting or updating a record does nothing; the data resets on page reload.
3. **Accessibility**: Use semantic HTML (`<button>`, `<a>`, proper heading hierarchy) but we're not aiming for WCAG compliance in v1.
4. **Browser dev tools**: Use the browser's developer tools to inspect and debug the dashboard. Tailwind's browser CLI will auto-compile classes.
5. **Future iterations**: Once the team validates this prototype, pass the HTML to backend developers. They can replace the hardcoded data with API calls.
6. **Tailwind utilities**: Stick to Tailwind's built-in utilities. Avoid custom CSS where possible; use `@apply` sparingly.

---

## End of Specification

**Approval**: Ready for implementation by frontend developer.  
**Next step**: Build `admin-panel.html` according to this specification.
