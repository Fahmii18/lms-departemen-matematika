---
name: LMS Matematika
colors:
  surface: '#f7f9fb'
  surface-dim: '#d8dadc'
  surface-bright: '#f7f9fb'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f2f4f6'
  surface-container: '#eceef0'
  surface-container-high: '#e6e8ea'
  surface-container-highest: '#e0e3e5'
  on-surface: '#191c1e'
  on-surface-variant: '#444651'
  inverse-surface: '#2d3133'
  inverse-on-surface: '#eff1f3'
  outline: '#757682'
  outline-variant: '#c5c5d3'
  surface-tint: '#4059aa'
  primary: '#00236f'
  on-primary: '#ffffff'
  primary-container: '#1e3a8a'
  on-primary-container: '#90a8ff'
  inverse-primary: '#b6c4ff'
  secondary: '#0058be'
  on-secondary: '#ffffff'
  secondary-container: '#2170e4'
  on-secondary-container: '#fefcff'
  tertiary: '#1d2b3d'
  on-tertiary: '#ffffff'
  tertiary-container: '#334154'
  on-tertiary-container: '#9eadc4'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#dce1ff'
  primary-fixed-dim: '#b6c4ff'
  on-primary-fixed: '#00164e'
  on-primary-fixed-variant: '#264191'
  secondary-fixed: '#d8e2ff'
  secondary-fixed-dim: '#adc6ff'
  on-secondary-fixed: '#001a42'
  on-secondary-fixed-variant: '#004395'
  tertiary-fixed: '#d5e3fc'
  tertiary-fixed-dim: '#b9c7df'
  on-tertiary-fixed: '#0d1c2e'
  on-tertiary-fixed-variant: '#3a485b'
  background: '#f7f9fb'
  on-background: '#191c1e'
  surface-variant: '#e0e3e5'
typography:
  display:
    fontFamily: Inter
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Inter
    fontSize: 30px
    fontWeight: '600'
    lineHeight: 38px
    letterSpacing: -0.015em
  headline-lg-mobile:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-md:
    fontFamily: Inter
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Inter
    fontSize: 20px
    fontWeight: '600'
    lineHeight: 28px
  title-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 24px
  title-sm:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '600'
    lineHeight: 20px
  body-lg:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 26px
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 22px
  body-sm:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 18px
  label-md:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.02em
  label-sm:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: '600'
    lineHeight: 14px
    letterSpacing: 0.04em
  code-formula:
    fontFamily: JetBrains Mono
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 2rem
  margin-mobile: 1rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.5rem
  space-xl: 2.5rem
---

## Brand & Style

The design system embodies the intellectual rigor, clarity, and institutional dignity of a top-tier university Mathematics Department. It addresses three primary cohorts: faculty researchers/lecturers, undergraduate and graduate mathematics students, and academic administrators. 

The aesthetic is grounded in **Corporate / Modern Academic Minimalism**: structured, quiet, highly legible, and free from superfluous decorative distraction. The interface prioritizes deep focus, logical hierarchy, mathematical notation legibility, and high-density data management.

Key emotional anchors:
- **Authority and Rigor:** Deep academic navy foundations deliver institutional gravitas and institutional trust.
- **Clarity and Precision:** Generous typographic rhythm and crisp structural boundaries eliminate cognitive fatigue during complex problem-solving and syllabus parsing.
- **Institutional Identity:** Integration of university emblems, structured module ribbons, and authentic Indonesian academic terminology (`KRS`, `SKS`, `Tugas Kuliah`, `Ujian Akhir Semester`, `Nilai Mahasiswa`, `Presensi Perkuliahan`).

## Colors

The system uses a strictly controlled institutional palette designed to sustain long study sessions and intensive administrative grading workflows without visual exhaustion.

- **Primary (`#1e3a8a` to `#1e40af`):** Academic Deep Navy. Anchors top navigation bars, primary calls-to-action, section headers, active course indicators, and institutional branding marks.
- **Secondary (`#3b82f6`):** Vibrant Academic Cobalt/Indigo. Serves as active interactive highlights, link treatments, focus state rings, and progress markers.
- **Tertiary (`#475569`):** Slate Gray. Provides calibrated metadata hierarchy, inactive course cards, subtle borders, table column headers, and secondary navigational items.
- **Neutral Palette (`#f8fafc` Canvas, `#f1f5f9` Sub-surface, `#ffffff` Card Surface, `#0f172a` Primary Text):** Delivers clean contrast while avoiding harsh `#000000` pitch blacks, ensuring mathematical equations and LaTeX symbols render with razor-sharp edge contrast.
- **Functional Semantics:**
  - **Success / Status (`#059669` / Soft `#ecfdf5`):** Used for verified submissions (`Sudah Mengumpulkan`), passing grades, active semesters (`Semester Aktif`), and presence tags (`Hadir`).
  - **Warning (`#d97706` / Soft `#fffbeb`):** Pending approvals (`Menunggu Persetujuan KRS`), revision required, upcoming assignment deadlines (< 24 jam).
  - **Error / Danger (`#e11d48` / Soft `#fff1f2`):** Missing submissions (`Terlambat`), prerequisites not met (`Prasyarat Belum Terpenuhi`), grade submission lockout.

## Typography

The design system utilizes **Inter** across all system levels to maintain maximum legibility, neutral tone, and exceptional numerical rendering (tabular figures enabled for grading rosters, course codes like `MAT301`, and GPA/IPK calculations).

For mathematical proofs, formula representations, raw LaTeX expressions, and course code tokens, the monospaced utility style **JetBrains Mono** is specified to ensure character alignment and ambiguity-free symbol discrimination (distinguishing 0/O, 1/l/I).

Guidelines:
- Mathematical variables inline with standard text must maintain adequate horizontal breathing room.
- Tabular figures (`tnum`) must be enforced on grade matrices, credit tally rows (`Total SKS`), and student identification lists (`NIM`).
- All display headers preserve tight negative tracking to maintain academic authority and visual compactness.

## Layout & Spacing

The structural layout utilizes a standard 12-column responsive fluid grid anchored by a fixed left-hand institutional navigation rail (260px wide on desktop; collapsible icon rail at 72px on compact viewports; drawer overlay on mobile).

### Breakpoints & Adaptability
- **Desktop (>= 1280px):** 12-column layout, 2rem page margin, 1.5rem gutter. Max-width container restricted to 1440px to retain optimum line lengths for academic readings.
- **Tablet (768px - 1279px):** 8-column layout, 1.5rem margin, 1rem gutter. Lateral navigation transforms into an icon dock; data tables become horizontally scrollable with pinned student identification columns.
- **Mobile (< 768px):** 4-column layout, 1rem margin, 1rem gutter. Persistent bottom navigation bar for quick access (`Beranda`, `Jadwal`, `Tugas`, `Akun`).

### Rhythm
The layout uses a standard 4px/8px incremental base rhythm. Vertical rhythm between modular course widgets, lecture units, and grading rubrics strictly observes `space-lg` (24px) for separated cards and `space-md` (16px) for intra-card component grouping.

## Elevation & Depth

This design system rejects deep blur skeuomorphism and floating ambient drop shadows in favor of **Tonal Layers paired with Crisp Low-Contrast Outlines**. Academic data density requires distinct, orderly boundaries rather than nebulous floating surfaces.

### Surface Hierarchy
1. **Base Surface (Level 0):** Background canvas `#f8fafc`. Completely flat.
2. **Elevated Surface (Level 1):** Course module containers, data tables, and sidebar components in pure `#ffffff`, bordered by a subtle structural rule (`1px solid #e2e8f0`).
3. **Interactive Floating Elements (Level 2):** Dropdown menus, modal dialogs, and popovers use crisp `#ffffff` with a controlled, highly-diffused administrative shadow: `box-shadow: 0 4px 6px -1px rgba(15, 23, 42, 0.08), 0 2px 4px -2px rgba(15, 23, 42, 0.04)` enclosed by `1px solid #cbd5e1`.

Focus rings for keyboard accessibility are sharp and unmistakable: `0 0 0 2px #ffffff, 0 0 0 4px #3b82f6`.

## Shapes

The system relies on a **Soft, Precision-Geared Shape Language (`roundedness: 1`)**. 

- Standard inputs, buttons, status tags, and table cells utilize `0.25rem` (4px) corner radii.
- Content cards, grade tables, and assignment panels employ `rounded-lg` (`0.5rem` / 8px).
- Modal overlays and slide-in panels employ `rounded-xl` (`0.75rem` / 12px).
- Pill shapes are strictly forbidden for buttons and cards; they are reserved exclusively for compact status tags (`Hadir`, `Aktif`) to avoid confusing interactive triggers with analytical metadata.

## Components

### Buttons
- **Primary:** Deep academic navy background (`#1e3a8a`), white text, 4px corner radius, bold 14px label. Hover: `#1e40af`. Active: `#172554`. Focus: 2px offset ring in `#3b82f6`.
- **Secondary / Outline:** Pure white background, 1px border `#cbd5e1`, text `#334155`. Hover: `#f8fafc` background with border `#94a3b8`.
- **Destructive:** Deep rose red (`#e11d48`), white text, for unrecoverable actions such as `Batalkan Pengajuan Skripsi` or `Hapus Tugas`.

### Input Fields & Selectors
- Standard height: 40px with crisp 1px borders in `#cbd5e1`.
- Active focus state immediately replaces border with `#3b82f6` accompanied by a distinct 3px outer glow ring (`rgba(59, 130, 246, 0.15)`).
- Clear, compact field labels formatted in Indonesian (`Nomor Induk Mahasiswa (NIM)`, `Mata Kuliah Prasyarat`, `Tahun Akademik`).

### Cards & Course Modules
- Pure white `#ffffff` surface, 8px border radius, encased in a 1px border (`#e2e8f0`).
- Top banner: 4px accent indicator stripe colored by course track (Pure Mathematics = Navy `#1e3a8a`, Applied Statistics = Emerald `#059669`, Computational Math = Slate `#475569`).
- Content includes: Course Code badge (`MAT204`), Title (`Analisis Real I`), Lecturer (`Prof. Dr. Ir. Hendra, M.Sc.`), and Progress bar indicating semester week (`Minggu 7 dari 16`).

### Chips & Academic Status Badges
- 4px or compact pill radius, 11px uppercase bold text with subtle background tinting:
  - `Selesai`: Emerald text `#047857` on `#ecfdf5` background.
  - `Tersedia`: Navy text `#1e3a8a` on `#eff6ff` background.
  - `Wajib Departemen`: Slate text `#334155` on `#f1f5f9` background.

### Data Tables (Roster & Grade Sheets / KHS)
- High visual density with fixed 44px row heights.
- Header row styled in `#f8fafc` with uppercase 11px tracking slate labels.
- Alternate zebra stripes disabled; row separation achieved via 1px border `#f1f5f9`.
- Numeric alignment: All grades (0-100), SKS values, and grade points (A, AB, B, etc.) aligned strictly to the right with monospace tabular figures.

### Mathematical Expression Blocks
- Container styled in `#f8fafc` with a left border accent (`3px solid #1e3a8a`).
- Embedded formulas (KaTeX/LaTeX) centered with horizontal scroll handling for expansive matrix computations.