## Linking a fact model to an ActiveRecord model

By default, a class inheriting from `ActiveReporting::FactModel` will assume the class is named `[ModelName]FactModel`. This will cause the fact model to link to an `ActiveRecord` model with the same name minus "FactModel".

For example, defining your fact model like the example below will auto link to the `Order` model.

```ruby
class OrderFactModel < ActiveReporting::FactModel

end
```

You can manually declare what model a fact model will link to via the `ActiveReporting::FactModel.use_model` method.

```ruby
class OrderFactModel < ActiveReporting::FactModel
  use_model SomeOtherModel
  # OR you may pass in a string or symbol
  # use_model :some_other_model
  # use_model 'some_other_model'
  # use_model 'SomeOtherModel'
end
```

