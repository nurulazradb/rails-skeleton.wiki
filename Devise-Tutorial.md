### To setup Devise

1. Create Member model for Skeleton app.

```
$ rails generate devise Member
```

2. Check migration script in `db/migrate` named `<timestamp>_devise_create_members.rb`. Assumed it's ok, then do

```
$ rails db:migrate
```

3. Update `app/application_controller.rb` to enable Devise authentication

```ruby
# app/application_controller.rb
# add the following code
before_action :authenticate_member!
```
