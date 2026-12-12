platform :ios, '18.0'
use_frameworks!
inhibit_all_warnings!

target 'IPTVLiteModern' do
  # libVLC 3.0.24 + FFmpeg 8.1: uygulama içine gömülü yedek oynatıcı.
  pod 'MobileVLCKit', '3.7.5'
end

post_install do |installer|
  installer.pods_project.targets.each do |target|
    target.build_configurations.each do |config|
      config.build_settings['ENABLE_BITCODE'] = 'NO'
      config.build_settings['ENABLE_USER_SCRIPT_SANDBOXING'] = 'NO'
    end
  end
end
