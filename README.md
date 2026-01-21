# 🚀 ReactForm – Visual React Form Builder (Export Real React Code)

**ReactForm** is a visual form builder for React developers.  
Build forms using drag-and-drop and **export clean, editable React code** — no vendor lock-in.

> Build forms visually → export clean React code → own it forever.

🌐 **Live App:** https://reactform.co

---

## ✨ Why ReactForm?

- 🧩 Drag & drop form builder
- ⚛️ Exports **real React components**
- 🎨 Tailwind CSS friendly
- 🔓 No runtime SDKs
- 🚀 Ideal for dashboards, admin panels & MVPs
- 👨‍💻 Built for developers (not no-code users)

> ReactForm does **not** host your forms.  
> Once exported, the code is 100% yours.

---

## 🖼️ Visual Builder

![ReactForm Builder](./assets/builder.png)

> Build visually. Preview instantly. Export clean code.

---

## 📦 Exported React Code (Real Output)

```jsx
import React, { useState } from 'react';

const GeneratedForm = () => {
  const [formData, setFormData] = useState({});

  const handleChange = (e) => {
    setFormData({
      ...formData,
      [e.target.name]: e.target.type === 'checkbox' ? e.target.checked : e.target.value,
    });
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log(formData);
  };

  return (
    <form className="bg-white p-6 rounded-lg shadow-md" onSubmit={handleSubmit}>
      <div className="grid grid-cols-2 gap-4 mb-4">
        <div>
          <label className="text-gray-700">First Name</label>
          <input type="text" name="firstname" className="w-full px-3 py-2 border rounded-lg" onChange={handleChange} />
        </div>

        <div>
          <label className="text-gray-700">Last Name</label>
          <input type="text" name="lastname" className="w-full px-3 py-2 border rounded-lg" onChange={handleChange} />
        </div>
      </div>

      <div className="mb-4">
        <label className="text-gray-700">Email</label>
        <input type="email" name="email" className="w-full px-3 py-2 border rounded-lg" onChange={handleChange} />
      </div>

      <div className="mb-4">
        <label className="text-gray-700">Message</label>
        <textarea name="message" rows="6" className="w-full px-3 py-2 border rounded-lg" onChange={handleChange} />
      </div>

      <button className="bg-blue-500 text-white px-4 py-2 rounded">Submit</button>
    </form>
  );
};

export default GeneratedForm;
```

---

## 🚀 Try It Live

👉 https://reactform.co

No money required.  
Build a form → export code → use it anywhere.
