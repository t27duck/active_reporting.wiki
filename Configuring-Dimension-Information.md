A dimension is either a column on the fact model or a relation to another table. They are used to group information together for aggregates. For example, a report on orders dimensioned by sales agent would join the orders fact model to agents and yields data grouped by agent.

## Declaring dimensions on a fact model

You must declare what a fact model is dimensional by. A valid dimension is a column on the fact model's ActiveRecord model or a `belongs_to`/`has_one through` relationship. `has_many` relationships do not work (well) at all.

```ruby
class TicketFactModel < ActiveReporting::FactModel
  dimension :creator # belongs_to relationship
  dimension :assignee # belongs_to relationship
  dimension :category # Column on the tickets table
end
```

## When a fact model is used as a dimension

When another fact model uses a relationship as a dimension, that ActiveRecord model's fact model class can hold configuration information for how to act when used as a dimension.

By default, it is assumed a dimension's label is a column called `name`. This can be changed on the fact model.

```ruby
class UserFactModel < ActiveReporting::FactModel
  default_dimension_label :username
end
```

For dimensions that can have a hierarchy (such as a mobile phone), you can declare the what columns make it up. This will allow reports to dimension against a fact model and be able to use different labels to group by.

```ruby
class PhoneFactModel < ActiveReporting::FactModel
  hierarchy_labels [:model_name, :manufacturer, :os, :wireless_technology]
end
```

When referencing a dimension by it's hierarchy, you can declare to use a different label to use for display. For example, if you have a [date dimension](http://community.idera.com/blog/b/community_blog/posts/why-use-a-date-dimension-table-in-a-data-warehouse/), you could construct a hierarchy of day, month, year, quarter. Let's say you want to dimension by month but want to display the name of the month (a column on the table called "month_name") instead of the number (the "month" column). You can do that with this feature by declaring the hierarchical dimension "month" to have label of "month_name".

```ruby
class DateDimensionFactModel < ActiveReporting::FactModel
  hierarchy_labels [:day, :month, :year, :quarter]

  hierarchy_label :month, :month_name
  hierarchy_label :quarter, :quarter_name
end
```