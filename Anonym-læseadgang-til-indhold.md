Anonyme brugere kan forlenes med rettighed til *at læse* indhold i Loop via følgende [`drush`](https://www.drush.org/)-besværgelse:

```shell
./vendor/bin/drush role:perm:add anonymous 'access comments, access content, access user profiles, entity print access bundle os2loop_documents_collection, entity print access bundle os2loop_documents_document, use search_api_autocomplete for os2loop_search_db, view media'
```