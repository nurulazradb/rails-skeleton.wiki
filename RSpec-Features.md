This page will list of all possible rspec command to help you create your feature specs.

### Singular Feature Spec

Sometimes, we want to create a singular spec (RSpec by default will create plural feature spec).

```bash
$ rails generate rspec:feature visitors_see_home_page --singularize
```

Let's assume that we have `root 'home#index'` which refers to the home page landing html.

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