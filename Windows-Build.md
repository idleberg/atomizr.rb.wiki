If you need a native Windows executable, you can build one with [Ocra](https://github.com/larsch/ocra), using the following steps.

```bash
# install ruby gems
bundle install

# build app
ocra atomizr --output atomizr.exe --add-all-core --gemfile Gemfile --no-dep-run --gem-full --chdir-first --console
```