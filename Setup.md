1. Follow the steps [here](https://gorails.com/setup/ubuntu/14.04) to set up a development environment on your machine. **We are using Ruby 2.2.0.** (You can easily switch though once you have installed rbenv.)

1. Clone the repository onto your machine.

1. Enter the repository and do:

    1. `bundle` to install all of the gems

    1. Try deploying:

        * `bundle exec cap production deploy` to deploy the master branch
        * `bundle exec cap development deploy` to deploy the development branch

1. To run the server locally, do `bundle exec rails server`. You can access the server at `http://localhost:3000/`.