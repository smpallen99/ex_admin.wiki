Authorization can be added to an project using `ex_admin` by implementing the `ExAdmin.Authorization` protocol. Here is an example of the `lib/my_project/authorization.ex` file you can place in your project's `lib` directory. This example authorizes based on the `admin` boolean field in the User model.

```elixir
alias MyProject.Authentication, as: Auth
alias MyProject.Authorization, as: Authz

defimpl ExAdmin.Authorization, for: MyProject.ExAdmin.User do
  def authorize_query(defn, conn, query, action, id),
    do: Authz.authorize_user_query(defn, conn, query, action, id, Auth.current_user(conn))
  def authorize_action(defn, conn, action),
    do: Authz.authorize_actions(defn, conn, action, Auth.current_user(conn),
          except: [:create, :new, :destroy, :delete])
end

defimpl ExAdmin.Authorization, for: MyProject.ExAdmin.Product do
  def authorize_query(_defn, _conn, query, _action, _id), do: query
  def authorize_action(defn, conn, action),
    do: Authz.authorize_actions(defn, conn, action, Auth.current_user(conn),
          only: [:index, :show])
end
defimpl ExAdmin.Authorization, for: MyProject.ExAdmin.Version do
  def authorize_query(_defn, _conn, query, _action, _id), do: query
  def authorize_action(defn, conn, action),
    do: Authz.authorize_actions(defn, conn, action, Auth.current_user(conn),
          only: [:index, :show])
end
defimpl ExAdmin.Authorization, for: MyProject.ExAdmin.Account do
  def authorize_query(_defn, _conn, query, _action, _id), do: query
  def authorize_action(defn, conn, action),
    do: Authz.authorize_actions(defn, conn, action, Auth.current_user(conn),
          except: [:delete, :destroy])
end

defmodule MyProject.Authorization do
  import Ecto.Query
  require Logger

  def authorize_user_query(_, _conn, query, _, _, %{admin: true}), do: query
  def authorize_user_query(_, _conn, query, _, _, user) do
    id = user.id
    where(query, [u], u.id == ^id)
  end

  def authorize_actions(_, _, _, %{admin: true}, _), do: true
  def authorize_actions(_defn, _, action, _, actions) when is_atom(action) do
    only = actions[:only]
    except = actions[:except]
    cond do
      is_list(only) -> action in only
      is_list(except) -> not action in except
      true -> false
    end
  end
end
``` 