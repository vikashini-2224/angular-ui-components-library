> **Repository status: documentation only.** This repository contains design and usage notes for an Angular UI component library. The component counts, implementation details and examples below describe the proposed project scope; no application source code is present here to verify them.

# Angular UI Components Library

A reusable, scalable Angular component library built to accelerate UI development across multiple projects. Includes 15+ production-ready components with TypeScript support and SCSS theming.

![Angular](https://img.shields.io/badge/Angular-17-red?style=for-the-badge&logo=angular)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=for-the-badge&logo=typescript)
![SCSS](https://img.shields.io/badge/SCSS-Styling-pink?style=for-the-badge&logo=sass)
![Storybook](https://img.shields.io/badge/Storybook-Documented-ff4785?style=for-the-badge&logo=storybook)

---

## 🚀 Features

- 🧩 15+ reusable, production-ready Angular components
- 🎨 SCSS theming with CSS variables for easy customization
- 📖 Storybook documentation for all components
- ✅ Jasmine unit tests for every component
- ♿ WCAG accessibility standards compliant
- 📱 Mobile-first responsive design
- 🔧 Easy to integrate with any Angular project

---

## 🧩 Components Included

| Component | Description |
|---|---|
| `AppButtonComponent` | Customizable button with variants |
| `AppInputComponent` | Form input with validation display |
| `AppModalComponent` | Reusable modal dialog |
| `AppTableComponent` | Sortable, paginated data table |
| `AppCardComponent` | Flexible card layout |
| `AppLoaderComponent` | Loading spinner & skeleton |
| `AppToastComponent` | Notification toast messages |
| `AppBreadcrumbComponent` | Navigation breadcrumb |
| `AppPaginationComponent` | Data pagination control |
| `AppDropdownComponent` | Custom select dropdown |
| `AppChipComponent` | Tag / chip display |
| `AppDatePickerComponent` | Date selection input |
| `AppSearchComponent` | Search input with debounce |
| `AppSidebarComponent` | Collapsible sidebar navigation |
| `AppHeaderComponent` | App header with user menu |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Angular 17 | Framework |
| TypeScript | Language |
| SCSS | Styling & Theming |
| Storybook | Component Documentation |
| Jasmine | Unit Testing |
| Angular CDK | Accessibility & Overlays |

---

## 📁 Project Structure

```
src/
├── lib/
│   ├── components/
│   │   ├── button/
│   │   │   ├── button.component.ts
│   │   │   ├── button.component.html
│   │   │   ├── button.component.scss
│   │   │   └── button.component.spec.ts
│   │   ├── input/
│   │   ├── modal/
│   │   ├── table/
│   │   └── ...more components
│   ├── directives/
│   ├── pipes/
│   └── styles/
│       ├── _variables.scss
│       ├── _mixins.scss
│       └── _themes.scss
└── stories/              # Storybook stories
```

---

## 📦 Usage

```typescript
// Import in your Angular module
import { AppButtonComponent } from 'angular-ui-components-library';

@NgModule({
  imports: [AppButtonComponent]
})

// Use in template
<app-button variant="primary" size="md" (clicked)="onSubmit()">
  Submit
</app-button>
```

---

## 🎨 Theming

```scss
// Override default theme variables
:root {
  --primary-color: #1A56A0;
  --secondary-color: #6C757D;
  --success-color: #28A745;
  --font-family: 'Inter', sans-serif;
  --border-radius: 8px;
}
```

---

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/vikashini-v/angular-ui-components-library.git

# Install dependencies
npm install

# Run Storybook
npm run storybook

# Run tests
ng test
```

---

## 👩‍💻 Developer

**Vikashini V**
- 📧 vikhashinivenkat@gmail.com
- 🔗 [LinkedIn](https://linkedin.com/in/vikashini-v-297405236)
- 📍 Chennai, Tamil Nadu
