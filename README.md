# React Toast

A lightweight, zero-dependency React toast notification library built with React, TypeScript, Vite, and Tailwind CSS.

## Features

- 🚀 Zero dependencies (except React peer deps)
- 🎯 Call `toast()` from anywhere - even outside React components
- 🎨 Tailwind CSS styling - no inline styles
- 📦 Tiny bundle size
- 🔥 SSR safe
- 💪 TypeScript support
- 🎭 Beautiful animations
- 🎨 Customizable colors and positions
- 🚫 No React Context/Provider required

## Installation

```bash
npm install @your-scope/react-toast
```

## Setup

Import the CSS in your app entry point:

```typescript
import '@your-scope/react-toast/styles.css';
```

That's it! No Provider or wrapper needed.

## Usage

### Basic Usage

```typescript
import { toast } from '@your-scope/react-toast';

// Simple toast
toast('Hello World!');

// With options
toast('Custom toast', {
  duration: 5000,
  position: 'top-right',
  color: 'success',
  closable: true
});
```

### Toast Types

```typescript
// Success
toast.success('Operation successful!');

// Error
toast.error('Something went wrong!');

// Info
toast.info('Here is some information');

// Warning
toast.warning('Please be careful!');
```

### Dismissing Toasts

```typescript
// Manual dismiss
const id = toast('This can be dismissed');
toast.dismiss(id);

// Clear all toasts
toast.clear();
```

### Options

```typescript
interface ToastOptions {
  duration?: number;        // Auto-dismiss time in ms (default: 3000, 0 = no auto-dismiss)
  position?: ToastPosition; // 'top-right' | 'top-left' | 'bottom-right' | 'bottom-left'
  color?: ToastColor;       // 'success' | 'error' | 'info' | 'warning' | custom
  closable?: boolean;       // Show close button (default: true)
  className?: string;       // Additional CSS classes
}
```

### Positions

- `top-right` (default)
- `top-left`
- `bottom-right`
- `bottom-left`

### Custom Colors

```typescript
toast('Custom color toast', {
  color: 'purple' // Will use bg-purple-500
});
```

### Use Anywhere

Works in React components:

```typescript
function MyComponent() {
  return (
    <button onClick={() => toast.success('Clicked!')}>
      Click me
    </button>
  );
}
```

Works outside React:

```typescript
// In a utility function
export function saveData() {
  try {
    // Save logic
    toast.success('Data saved!');
  } catch (error) {
    toast.error('Failed to save');
  }
}

// In an API client
fetch('/api/data')
  .then(() => toast.success('Data loaded'))
  .catch(() => toast.error('Load failed'));
```

## API Reference

### `toast(message, options?)`

Shows a toast notification.

**Returns:** `string` - Toast ID

### `toast.success(message, options?)`

Shows a success toast.

**Returns:** `string` - Toast ID

### `toast.error(message, options?)`

Shows an error toast.

**Returns:** `string` - Toast ID

### `toast.info(message, options?)`

Shows an info toast.

**Returns:** `string` - Toast ID

### `toast.warning(message, options?)`

Shows a warning toast.

**Returns:** `string` - Toast ID

### `toast.dismiss(id)`

Dismisses a specific toast.

**Parameters:**
- `id: string` - Toast ID returned from toast()

### `toast.clear()`

Clears all toasts.

## Architecture

- **Global Store**: Toast state managed outside React (no React imports in store)
- **Auto-mounting**: Container automatically mounts on first toast
- **Auto-unmounting**: Container unmounts when no toasts remain
- **Single Root**: Reuses same React root for efficiency
- **SSR Safe**: No window/document access at import time
- **Portal-based**: Renders at document body level

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Dev mode
npm run dev
```

## License

MIT

# customToastNPM
