# Editorial Style and SEO Structure

Use this guide when you write or change a report page, such as `/httpo/` or `/co2/`.
It collects the rules the current pages already follow.

## Who reads the page

A page starts with the goal and gets more technical further down.

| Part of the page | Reader | What to write |
|---|---|---|
| Hero | Managers and site owners | The goal and the decision it helps with |
| About and "Inside the report" | People who will use the report | What the report shows and why it helps |
| FAQ | People with technical questions | Methods, limits, scales and plans |

## Hero

1. **Eyebrow:** always "Reports. Decisions. Results."
2. **Title (`h1`):** the report name and the word "Report".
3. **First line:** what kind of report it is, in everyday words.
   - Free reports: "Website security report every week in your inbox."
   - Paid reports: "Web analytics report delivered directly to your inbox."
4. **Paragraph:** one or two sentences. Say why the subject matters or what the goal is.
   Then say what the reader will know, and the next step, such as "what to prioritize" or
   "where to focus next". Name the subject in everyday words, such as security or sustainability.

Do not put units, scales, formulas or long lists of metrics in the hero.

| Avoid | Prefer |
|---|---|
| "Know how much CO2 one visit to your page produces, how it rates from A+ to F..." | "Every visit to your website uses energy and has an impact on the environment. Make sustainability part of your decisions..." |

## Writing rules

- Use short sentences and speak to the reader as "you".
- Say why a number matters before you explain the number.
- Do not promise results. The report shows where to improve. It does not improve the site.
- Say when a value is an estimate, in the FAQ or the About section.
- Check every fact against the product: plans, schedules, limits and data sources.

## Page structure

Keep this order, so all report pages work the same way:

1. Hero
2. Subscribe (`#Subscribe`)
3. About the report and where the data comes from (`#About`)
4. Report catalog (`#Catalog`)
5. Inside the report (`#Report`)
6. FAQ (`#FAQ`), when the page has one
7. Contact (`#Contact`)

## SEO checklist

- **One topic per page.** Each report page covers its own subject. Choose one main phrase,
  such as "website carbon footprint", and use it in the title, `h1`, description and an `h2`.
- **Title:** "<Report name> Report | WebPerformance Report". Sample reports use
  "<Report name> Report Sample".
- **Description:** unique for each page, up to about 155 characters. Start with the goal.
- **Share texts:** `og:title`, `og:description`, `twitter:title` and `twitter:description`
  describe the same page. Use a share image made for the report.
- **Headings:** one `h1`. Use `h2` for sections and `h3` inside them. Do not skip a level.
- **Links:** use words that describe the target page. Link related reports to each other,
  for example `/gsc/` and `/gsc-ai/`. Add new reports to the shared catalog.
- **Images:** describe what the image shows in `alt`, and set `width` and `height`.
- **Canonical and sitemap:** the layout and `sitemap.njk` create them. Add thank-you pages
  to the `excluded` list in `sitemap.njk`.

No keyword research with search volumes has been done for these pages yet.
