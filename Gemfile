source "https://rubygems.org"

gemspec

group :test do
  gem "syslog" # this is a workaround for ruby 3.4 support in berkshelf 8.0.22 and can be removed when a new version of berkshelf is released
  gem "berkshelf"
  gem "minitest"
  gem "mocha"
  gem "rake", ">= 11.0"

  source "https://rubygems.cinc.sh" do
    gem "cinc-auditor-bin"
  end

  # Use the Test Kitchen 5 fix until it is available in a RubyGems release.
  gem "kitchen-cinc-auditor", github: "test-kitchen/kitchen-cinc-auditor", ref: "9610613770ff67005798c7ffe5119c81e9b3ab1a"
end

group :development do
  gem "yard" # `rake doc` -- documentation is not gated in CI
end

group :cookstyle do
  gem "cookstyle", "~> 9.0"
end
