source "https://rubygems.org"

# Pages 233 allows patched Rubyzip 3.x, but its CommonMarker 0.23.x requires Ruby < 4.
# Keep both bounds so Bundler cannot fall back to Pages 223 on Ruby 4.
ruby ">= 3.3", "< 4.0"

# Use `bundle exec jekyll serve` locally. Production builds need the repository name:
# JEKYLL_ENV=production PAGES_REPO_NWO=fmglobal/firemodelingworkshop bundle exec jekyll build --trace
gem "minima", "~> 2.5"
gem "github-pages", ">= 233", group: :jekyll_plugins

group :jekyll_plugins do
  gem "jekyll-feed", "~> 0.12"
end

# Windows and JRuby does not include zoneinfo files, so bundle the tzinfo-data gem
# and associated library.
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end

# Performance-booster for watching directories on Windows
gem "wdm", "~> 0.1.1", :platforms => [:mingw, :x64_mingw, :mswin]

# Lock `http_parser.rb` gem to `v0.6.x` on JRuby builds since newer versions of the gem
# do not have a Java counterpart.
gem "http_parser.rb", "~> 0.6.0", :platforms => [:jruby]
