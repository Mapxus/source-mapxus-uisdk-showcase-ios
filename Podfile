# Uncomment the next line to define a global platform for your project
# platform :ios, '9.0'

source 'https://github.com/Mapxus/mapxusSpecs.git'
source 'https://github.com/CocoaPods/Specs.git'

target 'UISDKKmpSample' do
  # Comment the next line if you don't want to use dynamic frameworks
  use_frameworks!

  # Pods for UISDKKmpSample
  pod 'DropInUISDK', :path => '../integration-dropin-ui-sdk-ios'
  #pod 'DropInUISDK-xd', :path => '../integration-mapxus-private-sdk-repo-ios/xd/integration-dropin-ui-sdk-ios-xd'
  #pod 'MapxusBaseSDK', :path => '../mapxus-base-sdk-ios'
  pod 'IQKeyboardManagerSwift'
  pod 'SVProgressHUD'
  pod 'SnapKit'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['ENABLE_USER_SCRIPT_SANDBOXING'] = 'NO'
    end
  end
  installer.generated_projects.each do |project|
    project.targets.each do |target|
      target.build_configurations.each do |config|
        config.build_settings['ENABLE_USER_SCRIPT_SANDBOXING'] = 'NO'
      end
    end
  end
end
