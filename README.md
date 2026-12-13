# Lama Almutairi

Source code for my academic website, built with [Astro](https://astro.build) and [Tailwind CSS](https://tailwindcss.com).

## Pages

| Tab      | File                       | Content                                  |
| :------- | :------------------------- | :--------------------------------------- |
| Home     | `src/pages/index.astro`    | Intro, photo and contact links           |
| About    | `src/pages/about.astro`    | Background                               |
| Projects | `src/pages/projects.astro` | Projects, each with an image and summary |
| Teaching | `src/pages/teaching.astro` | Teaching, each with an image and summary |
| CV       | `src/pages/cv.astro`       | CV shown as a PDF, with a download link  |

## Run locally

Requires Node 24 and [pnpm](https://pnpm.io).

```bash
pnpm install
pnpm dev
```

The site runs at `http://localhost:4321`.

| Command        | Action                      |
| :------------- | :-------------------------- |
| `pnpm dev`     | Start the local dev server  |
| `pnpm build`   | Build the site to `./dist/` |
| `pnpm preview` | Preview the build locally   |
| `pnpm check`   | Run type checks and lint    |

## Update the content

- **Projects and teaching:** edit the list at the top of `src/pages/projects.astro` or `src/pages/teaching.astro`. Each entry needs a `title` and `description`, and can also have an `image` and `imageAlt`. Teaching entries can have an `org` and `date` too. Entries without an image display as text only.
- **Project images:** put them in the matching folder below, then add `image: "/projects/marsam/my-image.png"` and an `imageAlt` description to the project entry in `src/pages/projects.astro` (using the correct folder and filename). Adding a file to a folder alone does not display it on the site. The `.gitkeep` files preserve empty folders in Git.

  ```text
  public/projects/
  ├── humain-one/
  ├── deep-sense/
  ├── crowds-and-urban-mobility-during-large-events/
  ├── marsam/
  ├── mazaduna/
  ├── intrusion-detection-system/
  ├── ai-smart-surgery-scheduling/
  └── twitter-sentiment-analysis/
  ```

- **Teaching images:** put them in the matching folder below, then add `image: "/teaching/teachable-machine/my-image.png"` and an `imageAlt` description to the entry in `src/pages/teaching.astro` (using the correct folder and filename). Adding a file to a folder alone does not display it on the site.

  ```text
  public/teaching/
  ├── ai-trends/
  ├── teachable-machine/
  └── front-end-web-development/
  ```

- **Project links:** add an optional `href` to an entry to make its title link to a project page, repository, or demo.
- **Additional images:** add `additionalImages: [{ src: "/projects/marsam/poster.jpeg", alt: "Marsam project poster" }]` to a project or teaching entry. These appear under “More images” beneath its main image. Click any image to open it at full size.
- **Home photo:** follow the comment next to the placeholder in `src/pages/index.astro`.
- **CV:** replace `public/Lama_Almutairi_CV.pdf`, keeping the same file name.
- **Contact links:** edit `src/components/SocialList.astro`.
- **Tabs, name and site URL:** edit `src/site.config.ts`.

## Deployment

The build output in `./dist/` is a static site. All internal links start from the site root, so the site must be served from the root of its domain rather than a subfolder. See [Astro's deployment guide](https://docs.astro.build/en/guides/deploy/github/) for GitHub Pages.

## Credits

Built on the [Astro Cactus](https://github.com/chrismwilliams/astro-theme-cactus) theme by Chris Williams, used under the MIT License. See [LICENSE](LICENSE).
