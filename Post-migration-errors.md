### Incorrect domain in link URLs

WordPress stores the domains in the database. If you performed the migration on a local or development server,
there's a good chance that the links will be incorrect after migrating to your live server. Use the Interconnect IT
utility to run a search and replace on your database. This will also correct changed database prefixes.

https://interconnectit.com/products/search-and-replace-for-wordpress-databases/


### ERROR: "You do not have sufficient permissions to access this page"

If you receive this error after logging in to your new WordPress installation, it's possible that the 
database prefix on your new WordPress site is not set correctly. This may happen if, for example, you used
a local WordPress installation to run the migration before setting up on your live WordPress installation.

Try running one of the queries below.

OPTION 1
> UPDATE wp_new_usermeta SET meta_key = REPLACE(meta_key,'oldprefix_','newprefix_');
> UPDATE wp_new_options SET option_name = REPLACE(option_name,'oldprefix_','newprefix_');

OPTION 2
> update wp_new_usermeta set meta_key = 'newprefix_usermeta' where meta_key = 'wp_capabilities';
> update wp_new_usermeta set meta_key = 'newprefix_user_level' where meta_key = 'wp_user_level';
> update wp_new_usermeta set meta_key = 'newprefix_autosave_draft_ids' where meta_key = 'wp_autosave_draft_ids';
> update wp_new_options set option_name = 'newprefix_user_roles' where option_name = 'wp_user_roles';

Sources:

1. http://wordpress.org/support/topic/you-do-not-have-sufficient-permissions-to-access-this-page-98
1. http://stackoverflow.com/questions/13815461/you-do-not-have-sufficient-permissions-to-access-this-page-without-any-change
