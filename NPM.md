Using NPM's package.json is a pain.  There is not service like pyup.io that can update the text file.
Run time updating the packages (below) does not update the badges.

"npm -gp outdated | cut -d: -f4 | xargs -n1 npm -g install"