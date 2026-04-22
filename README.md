# ReactForm.co — Visual React Form Builder

**Build forms visually. Publish with a link. Export clean React code.**

🌐 [reactform.co](https://reactform.co) — Free to use. No credit card required.

![ReactForm.co Builder](./assets/reactform-builder.png)

---

## What is ReactForm?

ReactForm is a drag-and-drop form builder built for React developers. You build your form visually, then choose what to do with it:

- **Publish it** — get a shareable link, collect responses in a dashboard, no backend needed
- **Export it** — download a clean `.jsx` component, drop it into your own project, no strings attached

---

## Features

### Builder
- Drag and drop fields onto a canvas with live preview
- Click any field to edit its label, placeholder, required toggle, and validation rules
- Reorder fields by dragging
- Group fields into sections with 1, 2, or 3 column layouts
- Toggle between desktop and mobile preview before publishing

### Field types
Text · Email · Number · Phone · URL · Password · Dropdown · Radio · Checkbox · Date · Textarea

### Conditional logic
Show or hide any field based on the value of another field. Works with equals, not equals, contains, is empty, greater than, less than.

### Publish and collect responses
- One click to publish — generates a public URL (`reactform.co/f/[id]`)
- Respondents fill in the form without an account
- Responses stored securely, visible only to you
- Response dashboard with a table view — one row per submission
- Free plan: 3 forms, 50 responses each

### Export React code
- Export any form as a self-contained `.jsx` component
- No runtime dependency on ReactForm
- Includes `useState`, `handleChange`, `handleSubmit` — ready to wire up to your own API
- Unlimited exports, no account required

### Other
- Dark mode
- Accent color presets
- Google and email/password sign-in

---

## Exported code example

```jsx
import { useState } from "react";

export default function ContactForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    message: "",
  });

  const handleChange = (e) => {
    const { name, value, type, checked } = e.target;
    setFormData((prev) => ({
      ...prev,
      [name]: type === "checkbox" ? checked : value,
    }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };

  return (
    <form onSubmit={handleSubmit} className="flex flex-col gap-4">
      <div>
        <label className="block text-sm font-medium mb-1">Name</label>
        <input
          type="text"
          name="name"
          value={formData.name}
          onChange={handleChange}
          className="w-full border rounded-lg px-3 py-2"
        />
      </div>
      <div>
        <label className="block text-sm font-medium mb-1">Email</label>
        <input
          type="email"
          name="email"
          value={formData.email}
          onChange={handleChange}
          className="w-full border rounded-lg px-3 py-2"
        />
      </div>
      <div>
        <label className="block text-sm font-medium mb-1">Message</label>
        <textarea
          name="message"
          rows={4}
          value={formData.message}
          onChange={handleChange}
          className="w-full border rounded-lg px-3 py-2"
        />
      </div>
      <button type="submit" className="bg-blue-600 text-white px-4 py-2 rounded-lg">
        Submit
      </button>
    </form>
  );
}
```

---

## Free plan

| | Free |
|---|---|
| Published forms | 3 |
| Fields per form | 10 |
| Responses per form | 50 |
| All field types | Yes |
| Conditional logic | Yes |
| Live preview | Yes |
| Code export | Unlimited |
| Response dashboard | Yes |

---

## Get started

👉 [reactform.co](https://reactform.co)

No account needed to build and export. Sign in with Google or email to publish and collect responses.
