## New Migrations

When you create a new migration for Pulitzer, in order to have semaphore find a schema.rb, you have to:
1. Temporarily copy the migration to `spec/dummy/db/migrate`
2. run `rake db:drop` in the dummy folder
3. run `rake db:create` in the dummy folder
4. run `rake db:schema:load` in the dummy folder
5. run `rake db:migrate` in the dummy folder
6. run `rake db:schema:dump` in the dummy folder
7. remove the migration from the dummy app `cd spec/dummy/db; rm -rf migrate`
8. profit.