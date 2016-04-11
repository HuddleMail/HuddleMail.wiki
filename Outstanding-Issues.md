* When creating a new dist* ribution group, there is ambiguity whether a user should enter a full email address or just the local part. E.g. chadtest1 vs chadtest1@huddlemail.xyz

* When submitting a new distribution group with the distribution group name left blank, the error message should be distinct from the label: Enter distribution group name.

* When submitting a new distribution group with the distribution group name as a full email address (chadtestdg@huddlemail.xyz), the distribution group is created. This allows for the creation of an illegal email address.

* After successful creation of a distribution group, the email address for the distribution group is missing.

* After successful creation of a distribution group, the list of recipients in the distribution group lists a single recipient with a blank email and blank associated public key.

* A user can view/edit any distribution group by supplying the dist_group.id in the url.

* After a user cancels their account, their previously created distribution groups remain in the system (although they are not longer accessible to the user if the user re-registers using the same email address).

* Orphaned distribution groups can no longer be directly modified or removed. A new distribution group with the same name can not be created while the orphaned distribution group exists.

* If a recipient is added with blank public key, the distribution group page reloads without adding the recipient; however, no reason is provided to the user.

* Duplicate recipient emails are allowed in distribution groups.

* A distribution group can not have its recipients removed by the creating user.

* When a recipient is removed from a distribution group (Destroyed), the user receives a confirmation that 'Distribution Group was successfully destroyed'; however, the confirmation message does not specify which distribution group.