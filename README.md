# WebPerformance Report Static Site

Web page performance test report every week in your inbox: [Website](https://webperformancereport.com/)

## Getting Started

### 1. Clone this Repository

```
git clone -b dev https://github.com/edwinmh/wpr-static-site
```

### 2. Navigate to the directory

```
cd wpr-static-site
```

### 3. Install dependencies

```
npm ci
```

### 4. Run Eleventy

```
npm run build
```

Or build and host locally for local development
```
npm start
```

Or build automatically when a template changes:
```
npx eleventy --watch
```

Or in debug mode:
```
DEBUG=* npx eleventy
```

## Writing for the website

See [Editorial Style and SEO Structure](docs/editorial-style-and-seo.md) before you write or change a report page.
