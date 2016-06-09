You could use `Phoenix.View.render` to render any template as a string and put it to the dashboard:

```elixir
defmodule Demo.ExAdmin.Dashboard do
  use ExAdmin.Register

  register_page "Dashboard" do
    menu priority: 1, label: "Dashboard"
    content do
      Phoenix.View.render(Demo.PageView, "index.html", [])
      |> Phoenix.HTML.safe_to_string
      |> raw
    end
  end
end
```