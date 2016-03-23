The Windows binary is built with [Ocra](https://github.com/larsch/ocra). Follow these steps to build your own:

```bash
# install ruby gems
bundle install

# build app
ocra atomizr --output atomizr.exe --add-all-core --gemfile Gemfile --no-dep-run --gem-full --chdir-first --console
```