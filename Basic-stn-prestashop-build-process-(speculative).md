```

download prestashop source to ps/
download stn source to stn/
download stn front office template to tmpl/
download stn back office template to backoffice/
download stn modules to modules/
download newsite configuration to new.conf

cp -r prestashop stnps
rsync -a stn stnps
cp -r tmpl stnps/themes/stn-newsite
cp -r backoffice stnps/backoffice/themes/stn
cp modules/* stnps/modules/
cp new.conf stnps/modules/stn-newsite/
tar -xzf stnps-new.tgz stnps
rmdir stnps

```

The tarball this creates would be used to create a Plesk addon that installs a new site, utilizing Plesk managed details where possible.