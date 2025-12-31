Welcome to the flutterlib wiki!

- CLI SDK must be installed (TODO)
  ```sh
  flutter upgrade
  ```
- Projects must have `snake_case` names
  ```sh
  flutter create foo_bar
  pushd ./foo_bar/

  # clear build cache after a flutter or xcode upgrade
  flutter clean
  ```
- Boilerplate
  ```sh
  flutter pub add --dev very_good_analysis
  ```
  replace all of `analysis_options.yaml` with just:
  ```yaml
  include: package:very_good_analysis/analysis_options.yaml
  ```
  ```sh
  flutter analyze
  ```   
- Set your Chromium browser
  ```sh
  CHROME_EXECUTABLE="/Applications/Brave Browser.app/Contents/MacOS/Brave Browser" flutter run -d chrome
  ```