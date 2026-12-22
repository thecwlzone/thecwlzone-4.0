---
author: Lehman
title: Vinyl Explorer App
description: A CWL Zone / ChatGPT Collaboration
publishedDate: 2026-12-23
tags:
  - software-development
  - ruby-and-rails
showToC: true
---

## Introduction

I recently attended the 9th annual Colorado Springs [record show](https://gazette.com/2026/11/23/colorado-springs-record-show-returned-for-its-ninth-year-on-saturday/). My vinyl collection consists of roughly 300 albums covering the years 1965 to 1988 when I purchased my first high-end CD player. It's always fun to hunt for obscure titles to add to my collection.

I noticed a number of people scanning their cell phones - "what's the app?" I asked. "Discogs" was the answer. OK...

[Discogs](https://www.discogs.com) is an international clearing house for all things musical, used mainly as a venue for collectors to buy and sell music in vinyl, CD, 8 track and even reel to reel formats. Founded in 2000, Discogs has literally millions of items to search in its database.

You can set up a free account, and then start building your collection by matching the master release in the Discogs database to your particular item. I had been wanting to catalog my collection for some time, and this looked like the "go to" app.

Warning: this is serious fanatic territory. As an example, a search on the Jimi Hendrix [Electric Ladyland](https://www.discogs.com/master/24535-The-Jimi-Hendrix-Experience-Electric-Ladyland?format=Vinyl) album yields 276 variations of the album, and that's just the vinyl format. You have to filter through the results to find your exact version based upon country of origin as well as the specific record plant that manufactured your version, among other things. Wow.

## Motivation

After entering about 60 albums, I wanted to search through it for various things, but the Discogs search is not all that robust. I consulted [ChatGPT](https://chatgpt.com) for searching advice, and was asked, "do you want to build your own search app?". Intriguing...

As a result, I now have a local web app that can read through my collection and find just about any detail I want. Here's what happened...

## Building The APP

I created a free tier account with [OpenAI](https://openai.com) while I was learning the basics of AI Engineering (as documented in [a few posts](/tags/artificial-intelligence/)), so using ChatGPT seemed like the logical choice.

### Architectural Considerations

The first architectural decision was what web framework to use - with 20+ years of [Ruby language](https://www.ruby-lang.org/en/) experience, it was either [Sinatra](ihttps://github.com/sinatra/sinatra) or [Ruby on Rails](https://rubyonrails.org). For a one-off, single user, local machine installation with no account credentials required, Sinatra was the best choice. The down side of not using Rails was the loss of the [ActiveRecord](https://guides.rubyonrails.org/active_record_basics.html) interface to the database. As a result, the Ruby code is liberally embedded with wild and wonderful [SQL](https://en.wikipedia.org/wiki/SQL) queries that interact with the [sqlite3](https://www.sqlite.org) database.

Your Discogs collection can be exported to a CSV file, and that acts as the input to the Vinyl Explorer. You do need a Discogs account to make this work - Discogs supplies an extensive [API](https://www.discogs.com/developers) for developers, but it does require authentication through your account in order to be accessible.

### Project Milestones

ChatGPT recommended the following project milestones:

1. **Browser foundation**

   Sinatra, database connection, home page and navigation.

2. **Collection browsing**

   Collection listing, sorting, pagination and release links.

3. **Search integration**

   Artist, musician and general collection searches.

4. **Release and musician exploration**

   Release details, credits, groups and memberships.

5. **Interface refinement**

   Layout, usability, responsive design and error handling.

6. **Collection maintenance**

   Import, enrichment, retry and backup procedures.

7. **Testing and release**

The completed project is a public [GitHub repo](https://github.com/thecwlzone/vinyl-explorer), including an extensive README file.

## Sample Output

The CSS styling is simple and minimal - just to enough to make everything readable and consistent.

Page one of the explorer collection looks like this:

![vinyl explorer page one view](@/assets/images/posts/vinyl_explorer_top_view.png)
_Vinyl Explorer Page One Of The Collection_

You can search by artist:

![vinyl explorer search by musician](@/assets/images/posts/vinyl_explorer_search_by_musician.png)
_Search By Artist_

Search by band:

![vinyl explorer search by musician](@/assets/images/posts/vinyl_explorer_search_by_band.png)
_Search By Band_

and view individual album details:

![vinyl explorer search by musician](@/assets/images/posts/vinyl_explorer_album_details.png)
_View Album Details_

## Discussion

Elapsed calendar time was from November 30th, to December 18th, an hour here and there on most days. I'm not sure I can accurately estimate the total development hours - it was pretty intense, actually.

The OpenAI free tier has context limits on ChatGPT conversations, so new chats needed to be periodically started. The project required a total of 26 conversations.

Once the Sintra framework was set up and the schema defined, ChatGPT generated almost the entire code base. I used the [neovim](https://neovim.io) editor to paste the AI generated code into the files, and a local terminal to run the tests and the validations.

I was amazed at the model's expertise in the use of Ruby and shell command line directives - I learned a lot from watching that stuff. The SQL queries are well beyond my mundane database capabilities.

## Conclusion

This was my first foray into agentic coding. I have been hearing people say how this is a game changer for software development - I was dubious, but not anymore.

There is a lot of controversy about AI code slop. The generated code for this project looks pretty good to me. Can the code benefit from any refactoring? Possibly. Do I understand what the code is doing? Pretty much, although it would be rough going for a rookie Ruby developer. Overall, I am very impressed with the finished product.

## Next Steps

I'll need some more time to study the finished code, and then I will probably follow up with a code evaluation using a different model. As I continue to add more albums to the collection I may find bugs or decide upon some new features that may need additional attention. For now, though, it's a wrap.
