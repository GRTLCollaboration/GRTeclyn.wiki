## 🌀 Welcome to the GRTeclyn Wiki!

This documentation is here to help you get started with **GRTeclyn**, a flexible and evolving numerical relativity code based on [AMReX](https://amrex-codes.github.io/amrex/).

> 🧭 Use the contents panel on the right (or bottom on smaller screens) to navigate the documentation.

---

### 📌 Where should I start?

Here are some suggestions depending on your goal:

---

#### 🧪 *I want to know if GRTeclyn is the right code for my research project*

- Start with the [**Capabilities**](Capabilities) page for an overview of GRTeclyn's current features.
- See [**Existing tools**](Existing-tools) for a deeper look at some key components.

> GRTeclyn is **not** a black-box code. You’ll need to understand how it works, and may need to write your own tools for specific applications.

⚠️ **Note:** GRTeclyn is under active development. Some features (e.g. AMR interpolation, puncture tracking, gravitational wave extraction) are not yet fully implemented.

If you're a **supervisor planning to assign a student**, please ensure:
- You have sufficient background in **numerical relativity** and **C++/GPU computing**.
- The project scope matches the complexity of the code.

👉 For simpler or introductory projects, consider using the 1D code [**engrenage**](https://github.com/GRTLCollaboration/engrenage/wiki), which runs easily on laptops.

---

#### 🖥 *I want to compile and run an example (e.g. binary black hole merger)*

Start with the [**Getting Started**](Getting-started) section. This step-by-step guide assumes:
- Basic command-line experience (e.g. new PhD student level).
- Access to a high-performance computing cluster (preferably with GPU support).

> While we provide laptop tips, realistic simulations require HPC.

---

#### 🛠 *I already have NR experience and want to use or adapt the code*

1. Still begin with [**Getting Started**](Getting-started) to ensure your environment is set up properly.
2. Then head to [**Doing Physics with GRTeclyn**](Doing-physics-with-GRTeclyn), which covers:
   - Code structure
   - Design philosophy
   - Guidance for adding your own physics

If you have questions, feel free to [**Contact us**](Contact-us) — we’ll try to help. But do keep in mind our unofficial motto:

> _“If you want it, you build it.”_

Before publishing results, don’t forget to check the [**License**](License) and [**Citation**](Citation) pages.

---

#### 🐛 *I found a bug*

Please file an issue on **GitHub**:
- Include your code version/commit hash
- Provide detailed steps to reproduce the issue

You can also [**Contact us**](Contact-us), but GitHub Issues are preferred for code-related problems.

> 🔄 If you recently pulled changes, check [**Updating your branches**](Updating-your-branches) for relevant updates.

---

#### 🤝 *I want to contribute to GRTeclyn*

That's great! 🎉  
See [**Contributing to GRTeclyn**](Contributing-to-GRTeclyn) for contribution guidelines and tips to get started.

---

### ⚠️ Disclaimer

> **GRTeclyn is a research code under active development.**  
> We aim to provide a stable core, but not all features are guaranteed to work perfectly.  
> **Use it at your own risk!**


