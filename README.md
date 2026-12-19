# fernfield-labs.github.io

The public website of Fernfield Labs, served by GitHub Pages at https://fernfield-labs.github.io (and at the custom domain while it is set).

- `index.md`: home page
- `pricejot/privacy/index.md`: PriceJot's privacy policy, at `/pricejot/privacy/`. The PriceJot app and its Play Console listing link to the github.io address, which keeps working if the custom domain is dropped. This file is the policy's only copy: edit it here. The PriceJot app repo (`ivant-dev/qpricemonitor`) holds no copy and only links to this address; its `docs/play-data-safety.md` holds the Play Console Data safety answers, so update the two together when what the app collects changes.
- `_layouts/default.html`, `assets/`: the shared layout, styles and logos

GitHub Pages builds the site with Jekyll from the `main` branch. To preview locally: `gem install jekyll kramdown-parser-gfm`, then `jekyll serve`.

Browser tools (for example a GUID generator or base64 encoder) can go in their own folders here, such as `/tools/guid/`, as plain HTML and JavaScript that run in the browser.

## Custom domain

Before `fernfield-labs.my` lapses, remove it under Settings > Pages (Custom domain) and delete the `CNAME` file, or github.io links will keep redirecting to a dead domain.
