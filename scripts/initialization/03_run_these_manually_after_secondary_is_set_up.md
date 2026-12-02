# Link /home/user/.xbindkeysrc to github dotfile
mkdir -p /media/secondary/repos/linux-files/configuration/dotfiles/

curl https://raw.githubusercontent.com/PockyBum522/linux-files/refs/heads/master/configuration/dotfiles/.xbindkeysrc > /media/secondary/repos/linux-files/configuration/dotfiles/.xbindkeysrc

sudo rm -f /home/david/.xbindkeysrc 2> /dev/null

ln -s /media/secondary/repos/linux-files/configuration/dotfiles/.xbindkeysrc /home/david/.xbindkeysrc


# Replace ~/Desktop with symlink to Seafile Desktop folder
cd ~
sudo rm -rf Desktop && sudo ln -s /media/secondary/Seafile/Documents/Desktop /home/david/

# NOTE: You may need to:
# nano ~/.config/user-dirs.dirs
# and fix the desktop path if desktop is showing home folder icons. This only happens if the Desktop refreshes before it can find the symlinked folder (Happens if the folder does not yet exist and later does.)
