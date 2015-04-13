My first goal was authentication.  I knew that I wanted this app to interact with 3rd party APIs, so I chose the [intridea/omniauth gem](https://github.com/intridea/omniauth).  This seemed like the easiest way to incorporate that functionality and take care of authentication all at once.  The omniauth gem is cool, because it breaks up different providers into their own gems called [strategies](https://github.com/intridea/omniauth/wiki/List-of-Strategies).  This gives me the flexibility to add as many or as few as I desire, and swap some out in the future without affecting others.

The process for incorporating different strategies is fairly simple.  I chose 5 total: [Twitter](https://github.com/arunagw/omniauth-twitter), [Google](https://github.com/zquestz/omniauth-google-oauth2), [Instagram](https://github.com/ropiku/omniauth-instagram), [Facebook](https://github.com/mkdynamic/omniauth-facebook) and [Identity](https://github.com/intridea/omniauth-identity).  I chose these for reasons ranging from perceived popularity of the service to features I had in mind for down the road. Incorporating a strategy requires 2 basic steps: 

1. add gem
2. add line in `config/initializers/omniauth.rb`

That's a bit of an oversimplification.  That second step requires that you first set up your app on the providers site, and retrieve a `key` and `secret` that will allow your application to exchange information with it.  I chose to use the Figaro gem to store the key/secret values, so that they could easily be referenced through the `ENV` hash, without risking accidently committing them.

Those are the two steps needed for adding any individual strategy, but there are a few core routes/controller-actions/models that are needed to request/accept/persist user data in general.

###Step 1, User requests authentication through strategy:

OmniAuth abstracts essentially this whole process away into a simple get request to `/auth/:provider`, where `:provider` is the name of the strategy.  The individual strategy gem takes care of sending the user to the appropriate page hosted by the given provider. 

###Step 2, The Callback:

Submitting the form on the provider's page will trigger a redirect to the url that you provided that provider when you set up your app (back when you were getting the key/secret).  I went with the one that is recommended in the OmniAuth README, `/auth/:provider/callback`.  In my `routes.rb` file I mapped this route to the `sessions#create` action.

###Step 3, The Action:

The OmniAuth gem takes all the information provided by the provider and injects it into the `ENV` hash with the key `omniauth.auth`.  Now, there are probably an infinite number of ways one could persist this data, but I went with a technique that is described in a [tutorial](http://blog.railsrumble.com/2010/10/08/intridea-omniauth/) that was referenced on the OmniAuth wiki.

The `create` action that this tutorial describes first checks to see if someone with the `uid` and `provider` that was passed into the `env[‘omniaith.auth’]` hash exists in the db.  If none exists, one is created, and either way that user is set as an instance variable in the ApplicationController and its `id` is saved to the `session[:user_id]`.

###Step 4, The Models:

In the previous step, I reference a user.  While I did implement a `User` model, and associated table in the db, its only column (at this point) is of type string and called name.  The actual authentication data (`uid` and `provider`) is stored in a table called `Authorization`.  A `User` has many `Authorizations`, and an `Authorization` `belongs_to` a `User`.  This is how a single user can utilize features offered by multiple providers.  

**GOTCHA**

I’m realizing now that there is a small issue with this implementation.  If a user authenticates with a provider, signs out and allows the session to expire, they will create a new user record if they tried to authenticate with a different provider instead of that Authorization being added to their existing User record…This might be an edge case, and would definitely be tricky to defend against, since there is currently no way to associate a new `provider` with an existing `user` unless they are logged in.


***RECAP:***

The above steps require the following to exist in my app…

1. A link to `/auth/:provider`.
2. A route matching the callback I declared with the various providers mapping to the `sessions#create` action.
3. A `SessionsController` with a `create` action.
4. A `User` and `Authorization` table with associated model and methods referenced in create action.