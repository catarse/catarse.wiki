# Admin User

With admin user you can access some restricted areas

#### Creating an admin

You can create a admin user directly via console, for do this you need to enter on the app folder and type the following instructions:

```
$ bundle exec rails console

$ admin = User.new({
	name: 'my-admin-name',
	email: 'my-admin@email.com',
	password: 'my-admin-password',
	password_confirmation: 'my-admin-password',
        admin: true
})

$ admin.save
```

Done, you already have an admin user, just try do login on browser :)

#### Troubleshooting

After create a user, we send a new_user_registration using a background job, so we need at least of redis-server running.


#### Restricted area paths

```
/admin
/admin/users
/admin/contributions
/admin/statistics
/admin/projects
/admin/financials
```
