I’ve decided that I’ve put it off long enough.  Right now, RhymeNinja consists of:

- 5 different ways to authenticate
- a settings page that allows users to manage how they authenticate (as of now they can only add methods)
- a form for creating and 'editing' Rhymes
- a Public Rhyme index and view page
- a table for users to manage their Rhymes

Ignoring the fact that the ‘Ninja’ that this app boasts is nothing more than a `<textarea>` at the moment, I feel like the core of the application is in place.  What comes next is the fun stuff…but, the foundation of RhymeNinja needs to be bullet proof, so 0% test coverage is unacceptable.

###Setup

To start, I added some gems... 

- [Pry](https://github.com/pry/pry)
- [factory_girl](https://github.com/thoughtbot/factory_girl)
- [RSpec](https://github.com/rspec/rspec-rails)
- [Capybara](https://github.com/jnicklas/capybara)

Pry and factory_girl were no brainers for me.  I’ve used them on every project that I’ve worked on and couldn’t imagine debugging specs and dealing with AR object dependencies without them.  I prefer RSpec to [minitest](https://github.com/seattlerb/minitest) solely because I don’t like typing underscores, and for no other reason.  I'm still not sure about Capybara...I like it for integration specs, but I don't really like integration specs.  They're slow, and since most of that functionality will be covered by my JS specs, I'm not sure if I'll use it. 

###Model Specs

At this point my models are pretty bare.  The logic they contain is mostly related to authentication (not surprising since it is the only thing that isn’t handled in Javascript).  That said, I still came across some issues as I combed through the code to test it.  One obvious and easy fix was the method `Authorization.find_convert_or_create_user`.  The method didn’t even reference the Authorization model…so, a quick cut and past over to the User model (along with a rename and removal of User class references) solved that little organization flaw.

A much larger issue became obvious when I began testing the Identity class.  I noticed that it wasn’t associated with any other model, and that Users that were created when someone signed up with an email didn’t have their name attr set.  It would seem that in the [RailsCast](http://railscasts.com/episodes/304-omniauth-identity) that I used as a template for my implementation of this feature, the Identity model didn’t _need_ to be explicitly associated with any other model.  Yes, it stores the email and password that a User uses to log in to their account, but the form is submitted to the [Identity gem](https://github.com/intridea/omniauth-identity), which returns a uid and provider that is stored on the user model, thus associating them implicitly.  In this way they are a lot like the accounts on the external services Users interact with through the Authorization model, but have no explicit connection to.  The reason that Users who signed in with this method were not getting names was rooted in an even larger problem.

My ideal flow for RhymeNinja would allow Users to anonymously create and browse rhymes, so that they could get a feel for the application without having to fill out any forms or connect any other accounts.  Once a User had played with the Ninja enough to want an account, they would create one, and have the last Rhyme they worked on automatically added to their new account.  In my haste to reach this goal, I decided that every time someone visited the root of my site, a new anonymous user would be created.  It was while implementing this that I introduced the bug…

    class AngularController < ApplicationController
      before_action :create_anon_if_no_current
    
      def front_end
        @user = current_user
      end
    end


    class ApplicationController < ActionController::Base
      .
      .
      .
      protected
    
      def create_anon_if_no_current
        self.current_user ||= User.create!(group: 1)
      end
    end


    class SessionsController < ApplicationController
      .
      .
      .
      def create
        auth = env["omniauth.auth"]
        unless @auth = Authorization.find_from_hash(auth)
          @auth = Authorization.create_from_hash(auth, current_user)
        end
        self.current_user = @auth.user
    
        add_temp_rhyme if current_user.authorizations.count == 1 && temp_rhyme_present?
        redirect_to root_url, notice: "Welcome, #{current_user.name}."
      end
      .
      .
      .
    end


    class Authorization < ActiveRecord::Base
      .
      .
      .
      def self.create_from_hash(hash, user = nil)
        user ||= User.create_from_hash!(hash)
        Authorization.create(user: user, uid: hash['uid'], provider: hash['provider'])
      end
     end

As you can see, because the user is never nil, one is never created with the name from the auth hash.  I feel like the best way to begin addressing this issue is to get rid of the `:create_anon_if_no_current` before action on the `AngularController#front_end` action, so that I don’t have to clean up a bunch of anon Users every day.  I still need a way to persist these rhymes so that they are stored on the new User if it is created.  I have a couple thoughts here…but I think I am going to store it on the client so that it isn’t a drain on my servers.  See the [Unauthenticated User Flow](https://github.com/danmee10/rhyme-ninja/wiki/Unauthenticated-User-Flow) post for more details on this.

###Controller Specs

--Coming soon