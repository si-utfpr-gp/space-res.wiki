# How to Install?
To start its development it is necessary to clone the project

### 1. Fork SR-UTFPR(GP) repository
Visit [github.com/si-utfpr-gp/space-res](https://github.com/si-utfpr-gp/space-res) and fork it.

### 2. Clone project:

Use the commands below to clone the project.

with ssh configuration in git:

    $ git clone git@github.com:si-utfpr-gp/space-res.git

otherwise

    $ git clone https://github.com/si-utfpr-gp/space-res.git

### 3. Access the project folder
Access the cdms folder:

    $ cd space-res

### 4. Install the Dependencies:
First, the two files found in the link [credentials]() must be added in the config/credentials folder 

in the first configuration, it is necessary to install the dependencies:

    $ docker compose run --rm app bundle install

### 5. Create database

    $ docker compose run --rm app rails db:create

### 6. Run the migrations

    $ docker compose run --rm app rails db:migrate


 and access 'http://localhost:3000' to view the rails default page

## Developing your contribution to the Project:

### 1. Update the Development Environment

it is necessary to ensure that the development is starting with the updated codes and the main branch, for this the checkout and pull is performed

    $ git checkout main

    $ git pull