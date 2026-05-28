# Frontend-Junior-Technical-Test---AngularObjective

# Angular Kanban — Frontend Junior Technical Test

A Kanban board application built with **Angular 17** and managed with **pnpm**.

---

## Prerequisites

Make sure you have the following installed before getting started:

- [Node.js](https://nodejs.org/) v18 or higher
- [pnpm](https://pnpm.io/) — fast, disk-efficient package manager

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/your-username/Frontend-Junior-Technical-Test---AngularObjective.git
cd Frontend-Junior-Technical-Test---AngularObjective/AngularKanban
```

### 2. Install pnpm (if not yet installed)

```bash
npm install -g pnpm
```

### 3. Install the Angular CLI globally

```bash
pnpm add -g @angular/cli@17
```

### 4. Approve build scripts (required on first install)

pnpm v9+ blocks packages from running install scripts by default. You'll need to approve `esbuild` before installing:

```bash
pnpm approve-builds
```

When prompted, select both **`esbuild@0.20.1`** and **`esbuild@0.21.5`** using `Space`, then press `Enter` to confirm.

### 5. Install dependencies

```bash
pnpm install
```

### 6. Run the development server

```bash
pnpm start
```

Open your browser at **http://localhost:4200** 🚀

---

## Common Commands

| Task                | Command                    |
|---------------------|----------------------------|
| Start dev server    | `pnpm start`               |
| Build for production| `pnpm ng build`            |
| Run unit tests      | `pnpm ng test`             |
| Generate component  | `pnpm ng g c my-component` |
| Add a package       | `pnpm add <package>`       |

---

## Troubleshooting

### `[ERR_PNPM_IGNORED_BUILDS]` error on `pnpm start`

This means esbuild's build scripts were blocked by pnpm. Run the following to fix it:

```bash
pnpm approve-builds
pnpm install
pnpm start
```

### `ng` command not found

Make sure the Angular CLI is installed globally and pnpm's bin directory is in your PATH:

```bash
pnpm add -g @angular/cli@17
```

If the issue persists on Windows, add the following to your system PATH manually:

```
C:\Users\<YourUsername>\AppData\Local\pnpm\bin
```

Or run:

```bash
pnpm setup
```

Then restart your terminal.

---

## Project Structure

```
AngularKanban/
├── src/
│   ├── app/          # Components, services, and modules
│   ├── assets/       # Static files
│   └── environments/ # Environment configs
├── angular.json      # Angular CLI configuration
├── package.json      # Project dependencies
└── pnpm-lock.yaml    # pnpm lockfile
```

---

## Built With

- [Angular 17](https://angular.io/)
- [pnpm](https://pnpm.io/)
- [TypeScript](https://www.typescriptlang.org/)