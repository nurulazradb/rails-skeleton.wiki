This page will list of all possible rspec command to help you create your feature specs.

### Singular Feature Spec

Sometimes, we want to create a singular spec (RSpec by default will create plural feature spec).

```bash
$ rails generate rspec:feature visitors_see_home_page --singularize
```

We add the following spec to check if the user be able to see the home page.

```ruby
scenario "by visiting the root path" do
  visit root_path
  expect(page).to have_content "Welcome to Skeleton App"
end
```

Update our `config/routes.rb` so that the `HomeController` index action to be our `root_path`.

```ruby
root 'home#index'
```

Next is to create our `HomeController` to fix our `rspec` test.

```bash
$ rails generate rspec:controller Home index \
--no-controller-specs \
--no-view-specs \
--no-helper-specs
```

With this, it will only create controller/views for us since we don't need to create spec for controller/views and helper at this moment

At this point, we want the home/index page to be publicly available. We need to make some adjustment to our `HomeController` class

```ruby
# app/controllers/home_controller.rb
skip_before_action :authenticate_member!
```