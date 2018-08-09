## Quick reference

### Updating and testing changes locally:
Clone the repo to your local machine.

In your fastlane project using the plugin change the line importing `fastlane-plugin-analyze-apk` in your `Gemfile` to this:

`gem "fastlane-plugin-analyze_apk", :path => "/route/to/your/local/plugin/folder"`

For every change you make on your local copy run `fastlane update_plugins` in your fastlane project.

### Publishing to [RubyGems.org](https://rubygems.org/gems/fastlane-plugin-analyze_apk):

Once you're ready to publish, update [version.rb](https://github.com/kochavi-daniel/fastlane-plugin-analyze-apk/blob/master/lib/fastlane/plugin/analyze_apk/version.rb) with the new version number.

Run `gem build fastlane-plugin-analyze_apk.gemspec` in the plugin's root folder which will generate the new gem file.

Push your new gem file to RubyGems using this command: `gem push fastlane-plugin-analyze-apk-x.y.z.gem` (x.y.z is your new version number)
