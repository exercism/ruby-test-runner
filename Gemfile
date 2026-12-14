source 'https://rubygems.org'

git_source(:github) do |repo_name|
  repo_name = "#{repo_name}/#{repo_name}" unless repo_name.include?("/")
  "https://github.com/#{repo_name}.git"
end

ruby '4.0.4'

gem "mandate", "~> 1.0.0"
gem 'rake'
gem 'mutex_m'
gem 'json'
gem 'minitest', '~> 5.27'

group :test do
  gem 'mocha'
  gem 'pry'
  gem 'simplecov', '~> 0.17.0'
  gem 'rubocop'
  gem 'rubocop-minitest'
  gem 'rubocop-performance'
end
