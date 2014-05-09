Say you have a list of posts on a page and you need to know whether the current user has voted on one or more posts.  
To save some queries you could prefetch the votes if you have an array of post ids.

```ruby
cache_voted = {}
current_user.find_votes(
  votable_type: :Post,
  votable_id: @posts.map(&:id)
)
.each do |vote|
  cache_voted[vote.votable_id] = vote.try(:vote_flag)
end
```

If there is a better solution, please edit away!