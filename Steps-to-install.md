# Automation coming

In the future we plan on releasing a fully automated environment preparation script. For now you have to be running a normal linux distribution, with Ruby 2.5.5 and Ruby Gems installed.

## Ubuntu install

This assumes you have Ruby 2.5.5 and Ruby Gems

> sudo apt install software-properties-common curl git dirmngr

Then you can

> gem install gtk3 activesupport

Then

> git clone https://github.com/tayjaybabee/eve-wetter.git && cd eve-wetter

> ./wetter

Profit? 


Alpha Note: 

Structure is all messed up and is not expected to stay the same

|eve-wetter
 wetter
 |backups
  .keep
 |application
  |ui
   |resources
    |media
     |animations
      <weather animations>
     |images
      <program static images>
   |gtk
    wetter_main.ui
   |wetter
 |conf
  settings.conf
  stats.conf
  stats.disabled # Lockfile for stats sharing opt-out
 Gemfile

   