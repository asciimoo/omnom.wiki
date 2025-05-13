# Omnom has entered the [Fediverse](https://en.wikipedia.org/wiki/Fediverse)

I'm happy to announce that [ActivityPub](https://en.wikipedia.org/wiki/ActivityPub) support has been implemented in Omnom, moreover Omnom can fluently communicate with [Mastodon](https://en.wikipedia.org/wiki/Mastodon_(social_network)) instances.

## What does that mean?

Omnom users can be followed from other Fediverse platforms like Mastodon, so nobody misses out on important websites anymore.

## What are the dependencies?

The only dependency is a running Omnom instance which is publicly accessible over HTTPS.

## How to use it?

Every Omnom user is a valid ActivityPub [actor](https://www.w3.org/TR/activitypub/#actors) which can be referenced by either `[username]@[omnom.domain]` (e.g. `testuser@omnom.zone`) or using the URL of their profile page (e.g. `https://omnom.zone/users/testuser`). Use one of these user handles in other Fediverse platforms to allow those services to discover Omnom users and make following available.

Example in Mastodon:
![Mastodon follow](https://github.com/asciimoo/omnom/blob/master/static/images/omnom_mastodon_follow.png)

The only thing left to do is hitting the "follow" button, after the Omnom user has been successfully found. Every new bookmark created from that point will show up in your feed.

Example in mastodon:
![Mastodon follow](https://github.com/asciimoo/omnom/blob/master/static/images/omnom_mastodon_post.png)