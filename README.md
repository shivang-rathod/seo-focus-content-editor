# SEO Focus Editor

Write, edit, and review SEO content in one browser workspace. SEO Focus Editor gives writers and SEO teams live feedback on readability, keyword use, headings, metadata, and links without interrupting the draft.

**[Open the live editor](https://seo-focus-content-editor.vercel.app/)** · No account or API key needed for the built-in checks.

## What you can do

- **Write and format drafts.** Use a rich-text editor for articles, landing pages, and content refreshes. Add headings, tables, images, and links, and navigate longer drafts with a clickable outline.
- **Improve readability.** See word count, estimated reading time, and Flesch Reading Ease. Find long sentences, dense paragraphs, and repeated sentence openings.
- **Review keyword use.** Track a primary keyword and up to three secondary keywords. Highlight them in the draft and inspect the frequency of one- to four-word phrases.
- **Check on-page SEO before publishing.** Review title and meta description lengths, heading structure, and internal and external links. Use the content health score and E-E-A-T suggestions to decide what to review next.
- **Prepare structured data.** Write FAQs and copy `Article` and `FAQPage` JSON-LD for your publishing workflow.
- **Work across formats.** Manage drafts in your browser and import or export Markdown, HTML, plain text, or JSON. You can also copy Markdown directly.

## A quick workflow

1. Start a new draft or import an existing article.
2. Add your target keyword and, if you want to classify links, your site domain.
3. Review readability, headings, metadata, and links. Fix what makes the draft clearer or more useful.
4. Export the article and review any generated JSON-LD before publishing in your CMS.

The content health and E-E-A-T scores are editorial aids, not Google metrics or ranking predictions. Treat keyword counts as a way to spot repetition, not a target to hit. Generating JSON-LD does not guarantee a rich result.

## Optional AI assistance

Open the **AI** tab and connect Google Gemini, OpenAI, or a custom endpoint with your own key. AI can suggest rewrites, draft titles and descriptions, and generate FAQ ideas. You can skip this setup and still use the editor and its built-in checks.

## Storage and privacy

Drafts and AI settings are stored in your browser. There’s no account or cloud sync, so export important drafts before clearing browser data or moving to another device.

When you use an AI feature, the editor sends the text needed for that request to the provider or endpoint you choose. API keys are stored in browser local storage, which is not an encrypted vault. Avoid saving shared or production keys on a shared device.

## Run locally

Use a supported Node.js version; Node.js 22 is recommended.

```bash
git clone https://github.com/shivang-rathod/seo-focus-content-editor.git
cd seo-focus-content-editor
npm install
npm run dev
```

Open `http://localhost:3000`. Run `npm run build` to generate the static site in `dist/`, or `npm run preview` to preview the production build locally after building it.

Built with React, TypeScript, Vite, Tailwind CSS, and Lucide.

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/shivang-rathod/seo-focus-content-editor/issues). For bug reports, include your browser, the steps to reproduce the problem, and a short non-sensitive example. Please don’t include API keys or private drafts.
