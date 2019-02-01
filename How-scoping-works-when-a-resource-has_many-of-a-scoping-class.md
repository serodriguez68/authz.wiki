In this post, we will discuss how Authz grants or denies access when a resource is related to many instances of a scoping class through a `has_many` or `has_many: through` association. We will use 2 examples to help us:

## Example 1: what is supported
Imagine a store app where admins configure on which `cities` each `product` is available.
```ruby
class Product < ApplicationRecord
  has_many :cities, through: :product_in_city
  include ScopableByCity
end
```
If a the product "Rocket Skates" is available in San Francisco, New York and Miami and the _Cali Sales Rep_ role has a `ScopableByCity = "San Francisco or Los Angeles"` `ScopingRule`, then the _Cali Sales Rep_ would have the "Rocket Skates" within its scope.


## Example 2: what is not supported
Imagine you run an online education platform where you give medals to your students and give them access to certain videos based on the combination of badges they have.
```ruby
class Video < ApplicationRecord
  # Means the medals a student must have to see the video
  has_many :medals, through: :video_medals
  include ScopableByMedal
end
```
If the "advanced train conductor" video is only available for students with the green AND blue medals, and a role "foo" has a `ScopableByMedal = "green"` `ScopingRule`, role "foo" would be able to see the video, and that is NOT the behaviour you want.

This means that rules that require having access to multiple resources at the same time to grant access are not supported by Authz.
