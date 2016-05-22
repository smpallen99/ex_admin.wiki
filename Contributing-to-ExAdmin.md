## Pull requests

Good pull requests - patches, improvements, new features - are a fantastic
help. They should remain focused in scope and avoid containing unrelated
commits.

**IMPORTANT**: By submitting a patch, you agree that your work will be
licensed under the license used by the project.

If you have any large pull request in mind (e.g. implementing features,
refactoring code, etc), **please ask first** otherwise you risk spending
a lot of time working on something that the project's developers might
not want to merge into the project.

Please adhere to the coding conventions in the project (indentation,
accurate comments, etc.) and don't forget to add your own tests and
documentation. When working with git, we recommend the following process
in order to craft an excellent pull request:

1. [Fork](http://help.github.com/fork-a-repo/) the project, clone your fork,
   and configure the remotes:

   ```bash
   # Clone your fork of the repo into the current directory
   git clone https://github.com/<your-username>/ex_admin
   # Navigate to the newly cloned directory
   cd ex_admin
   # Assign the original repo to a remote called "upstream"
   git remote add upstream https://github.com/smpallen99/ex_admin
   ```

2. Pick a project to interactively see your ExAdmin changes:

  * Create your own project or use one of the two working working demos:

    * [ExAdminDemo](http://demo.exadmin.info/admin) and its source at [ExAdminDemo Github](https://github.com/smpallen99/ex_admin_demo)
    *  [ContactDemo](http://demo2.exadmin.info/admin) and its source at [ContactDemo Github](https://github.com/smpallen99/contact_demo)
  * Change the :ex_admin dependency in your project to a path directive like

    ```elixir
      def deps do
        [
          {:ex_admin, path: "../ex_admin"}
        ]
      end
    ```

  * Get the new deps and remove the old build dir

    ```bash
    mix deps.get ex_admin
    rm -rf build/dev/lib/ex_admin
    ```
    
  * Now your project should be setup to your up your local changes every time you compile your project.

3. If you cloned a while ago, get the latest changes from upstream, and update your fork:

   ```bash
   git checkout master
   git pull upstream master
   git push
   ```

4. Create a new topic branch (off of `master`) to contain your feature, change,
   or fix.

   **IMPORTANT**: Making changes in `master` is discouraged. You should always
   keep your local `master` in sync with upstream `master` and make your
   changes in topic branches.

   ```bash
   git checkout -b <topic-branch-name>
   ```

5. Commit your changes in logical chunks. Keep your commit messages organized,
   with a short description in the first line and more detailed information on
   the following lines. Feel free to use Git's
   [interactive rebase](https://help.github.com/articles/interactive-rebase)
   feature to tidy up your commits before making them public.

6. Make sure all the tests are still passing.

   ```bash
   mix test
   ```

7. Push your topic branch up to your fork:

   ```bash
   git push origin <topic-branch-name>
   ```

8. [Open a Pull Request](https://help.github.com/articles/using-pull-requests/)
    with a clear title and description.

9. If you haven't updated your pull request for a while, you should consider
   rebasing on master and resolving any conflicts.

   **IMPORTANT**: _Never ever_ merge upstream `master` into your branches. You
   should always `git rebase` on `master` to bring your changes up to date when
   necessary.

   ```bash
   git checkout master
   git pull upstream master
   git checkout <your-topic-branch>
   git rebase master
   ```

Thank you for your contributions!