# Clearing settings and data

To clear out FieldWorks settings and data on a Linux test machine, rename or delete directories such as the following. Note that deleting some of these will delete user project data.

    ~/.config/fieldworks
    ~/.local/share/fieldworks
    ~/.local/share/SIL
    ~/.local/share/Geckofx
    ~/.mono/registry/CurrentUser/software/sil

Some of these directories may be used to store settings or data for other software, like WeSay or Pathway (so you may be deleting more than just FieldWorks data and settings). 

Directories can be deleting using a command such as

    rm -rf DIRECTORY
