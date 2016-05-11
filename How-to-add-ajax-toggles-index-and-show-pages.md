Simply add `toggle: true` to an `index column` or a `show row` do display `YES` `NO` buttons for a boolean field. 

```elixir
defmodule ContactDemo.ExAdmin.User do
  use ExAdmin.Register
  register_resource ContactDemo.User do
    index do
      column :username
      column :active, toggle: true
    end

    show user do
      attributes_table do
        row :username
        row :active, toggle: true
      end
    end
  end
end
```

The labels can be customized like:
```elixir
  row :active, toggle: ~w(On Off)
```

