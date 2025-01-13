# Migrating lists and archives

* grab list configs in /var/lib/mailman/lists from old box
* grab list archives in /var/lib/mailman/archives from old box

Then...
```bash
# you can get the list of lists by `ls /var/lib/mailman/lists |xargs` on the old box
lists='...'

domain='lists.linuxfests.org' # or for test lists2.socallinuxexpo.org

# Create lists
for list in $lists; do
  mailman3 create -N $list@$domain
done

# Import configs
for list in $lists; do
  mailman3 import21 $list@$domain /tmp/lists/$list/config.pck
done

# import mail archives - without initial indexing, as that can happen
# async after migration
for list in $lists; do
  # actual archive import
  echo "Importing archives for $list"
  mailman-web hyperkitty_import -l $list@$domain /tmp/archives/private/${list}.mbox/${list}.mbox
done

for list in $lists; do
  # required one-time full-text index (incremental updates are done by crons)
  echo "Indexing archives for $list"
  mailman-web update_index_one_list $list@$domain
done
```

# Wiping out lists and archives

To do the initial migration from scratch, you can wipe out the lists with:

```bash
# assuming $lists and $domain populated as above

for list in $lists; do
  echo "Removing $list"
  mailman3 remove $list@$domain
done
```

Then go to [the django admin](https://lists2.socallinuxexpo.org/admin/hyperkitty/mailinglist/) page, and delete the lists from there to remove the archives. Do everything except -chairs and -planning first to prevent timeouts, then do -planning and -chairs individually.
