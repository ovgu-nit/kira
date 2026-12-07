# KIRA Project Website

## Technical Details
This website is built with:

- [Jekyll](https://jekyllrb.com/) - Static site generator
- [Petridish theme](https://github.com/peterdesmet/petridish) - Research project website theme
- [GitHub Pages](https://pages.github.com/) for hosting

## Local Development

1. Install Ruby and Bundler
2. Clone this repository:
   ```bash
   git clone https://github.com/ovgu-nit/kira
   cd kira
   ```
3. Install dependencies:
   ```bash
   bundle config set --local path 'vendor/bundle'
   bundle install
   ```
4. Start local server:
   ```bash
   bundle exec jekyll serve
   ```
5. View website at: http://localhost:4000
