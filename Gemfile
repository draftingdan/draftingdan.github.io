# Local preview only (GitHub Pages builds the live site itself):
#   bundle install
#   bundle exec jekyll serve      -> http://localhost:4000
# Mirrors the Jekyll version and plugins GitHub Pages uses for this site.
source "https://rubygems.org"

gem "jekyll", "~> 3.10"
gem "kramdown-parser-gfm"

group :jekyll_plugins do
  gem "jekyll-seo-tag"
  gem "jekyll-sitemap"
  gem "jekyll-feed"
  gem "jekyll-redirect-from"
end

# Needed on newer Ruby / Windows
gem "webrick"
gem "csv"
gem "base64"
gem "bigdecimal"
gem "logger"
gem "tzinfo-data", platforms: [:mingw, :x64_mingw, :mswin]
