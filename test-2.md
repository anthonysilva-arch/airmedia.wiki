---
import WikiLayout from '../layouts/WikiLayout.astro';
---

<WikiLayout title="Getting Started">
  <h2>Opening the Project</h2>
  <p>To start, clone the repository and open it in VSCode:</p>
  <pre><code>git clone https://github.com/USERNAME/my-wiki.git
cd my-wiki
npm install
npm run dev</code></pre>

  <h2>Folder Structure</h2>
  <ul>
    <li><strong>src/pages/</strong> - Pages of the wiki</li>
    <li><strong>src/components/</strong> - Reusable components</li>
    <li><strong>public/</strong> - Images, PDFs, static files</li>
  </ul>
</WikiLayout>
