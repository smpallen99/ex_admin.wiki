The following illustrates how to customize actions, bypassing the default controller action for a given resource.

1. Create a new controller with the given action
2. Add a route for the action

See [`admin_resource_controller.ex`](https://github.com/smpallen99/ex_admin/blob/master/web/controllers/admin_resource_controller.ex) for ExAdmin's implementation of the resource controller.

## Example

```elixir
# web/controllers/model_controller.ex
defmodule MyProject.Admin.ModelController do
  @resource "models"
  use ExAdmin.Web, :resource_controller

  def update(conn, _defn, _params) do
    resource = conn.assigns.resource
    changeset = apply(defn.resource_model, defn.update_changeset, [resource, params[defn.resource_name]])
    # ...
  end
end
```

```elixir
# web/router.ex
scope "/admin", MyProject.Admin do
  put "/models/:id", ModelController, :update
end
```