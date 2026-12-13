---
title: ATproto Blogging
date: '2026-12-12T13:27:51-08:00'
draft: false
atUri: at://did:plc:emj5shb7m55aivo7ali4g3lb/site.standard.document/3n4lk3ywk5a2p
---

I really love reading technical blogs, and have always wanted
to do my own writing as well. I'm really inspired by people like
[Rain](https://sunshowers.io/) who are great technical communicators, and in an
age where bad writing has proliferated around the Internet due to LLMs, honing
my writing skills seems like a good idea. And technical blogs don't always have
to be super long. I want to start jotting down my thoughts somewhere.

And what better way to start than by exploring the most exciting thing happening
on the Internet right now: ATproto! The *Authenticated Transfer Protocol* is the
communication layer used by apps like Bluesky and Tangled for sharing data in
a way that is decentralized and avoids having your data owned by Meta. In 2020,
after watching [The Social Dilemma](https://www.imdb.com/title/tt11464826/),
I  decided to delete my Instagram and Snapchat (not just the apps, my whole
account). The idea of having these morally corrupt companies own my data and
sell it to third parties left a bad taste in my mouth. Bluesky is the first
social media account I created since then, and while I'm not an avid poster, I
do *love* the idea behind it and wanted to explore more of the "ATmosphere" (the
collection of applications using ATproto).

So I decided that I could feed two birds with one scone by using ATproto to set
up my new blog and also use my experience learning about it as the first bit
of content.

I use Hugo as a static site generator for my blog. Static site generators fill
a similar function to something like Wordpress, a content-management system,
but instead of having a UI and a bunch of buttons and a backend, I just have a
Git repository with a bunch of Markdown files. Each blog post is a new Markdown
file, and Hugo takes those files and turns them into HTML that can be displayed
in a browser.

But how does ATproto fit into this...

# Where does the blog post live?

I host my portfolio website and photo blog on Github Pages. The markdown files live in my Git repository and get generated into HTML that Github serves. But I want my blog post to accessible via ATproto, so I need to get it on there somehow...

I'm trying to build a mental map of how ATproto works and what the various
pieces are. It seems like the unit of data in ATproto is called a "record".
This could be a Bluesky post or a Git repo manifest on Tangled. It would
appear to follow that my blog post would be a record. Records can have what are
called "lexicons", which are standardized schemas for records (since records
are just JSON) that applications agree to use so that the data is predictable.
And it looks like there's already a lexicon for blog posts! It's called
[*standard.site*](https://standard.site/):

> Making content easier to discover, index, and move across the ATmosphere.

Neat! So now my understanding is that I want to turn my Markdown blog posts into
a record that follows the *standard.site* lexicon and upload it... somewhere? __Where does the blog post *live*?__

Okay, looking back through the docs, there are these things called
*PDS*es, or "personal data servers". According to the [ATproto
docs](https://atproto.com/guides/understanding-atproto), a PDS "host\[s\] user
accounts". Wait so are the records stored on the PDS?

Well, sort of yes, sort of no. There's a middle-layer. So my identity on ATproto
is `@jackgreenberg.co`. (I could dive into talking about DIDs now, but I'm going
to skip it for the sake of focus.) There is a "user repository" associated with
my identity:

> Each atproto account has a repository (or "repo") which stores all of their
> public data records.

So the blog post lives in my user repo, and the user repo is hosted on a PDS!
Which PDS? Well, I initially created my account on Bluesky, so it lives on a
PDS that Bluesky provides. During all of this research, I found a tool called
[Taproot](https://atproto.at/uri/at://did:plc:emj5shb7m55aivo7ali4g3lb) to be
incredibly useful. It's basically an explorer for ATproto data. If you check
the [PDS tab](https://atproto.at/uri/at://did:plc:emj5shb7m55aivo7ali4g3lb#pds)
for my user, (as of December 12, 2026)[^1] it shows that my PDS is
`https://earthstar.us-east.host.bsky.network`, which is hosted by Bluesky.

[^1]: Adding a date to hedge against a future where I host my own PDS...

So I guess there will be two versions: one hosted in my Git repo and one on
my Bluesky PDS. But what if the two start to drift? Can ATproto records be
modified? Yes! A record is identified by two parts: a fixed URI containing a
DID, collection, and rkey; and a content ID (CID), which contains a hash of the
content and changes with the underlying content.

## Publishing these words

In researching blogging on ATproto I came across
[Sequoia](https://sequoia.pub/), a commandline interface "for creating
standard.site documents from \[an\] existing static blog". And it supports Hugo! So let's give it a shot.

```console
$ npm i -g sequoia-cli
...
npm ERR! code EACCES
npm ERR! syscall mkdir
npm ERR! path /usr/local/lib/node_modules/sequoia-cli
npm ERR! errno -13
npm ERR! Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules/sequoia-cli'
npm ERR!  [Error: EACCES: permission denied, mkdir '/usr/local/lib/node_modules/sequoia-cli'] {
npm ERR!   errno: -13,
npm ERR!   code: 'EACCES',
npm ERR!   syscall: 'mkdir',
npm ERR!   path: '/usr/local/lib/node_modules/sequoia-cli'
npm ERR! }
npm ERR!
npm ERR! The operation was rejected by your operating system.
npm ERR! It is likely you do not have the permissions to access this file as the current user
npm ERR!
npm ERR! If you believe this might be a permissions issue, please double-check the
npm ERR! permissions of the file and its containing directories, or try running
npm ERR! the command again as root/Administrator.
```

Dang! I think there's probably a permissions issue with NPM...

```console
$ ls -lah /usr/local/lib/node_modules
total 20K
drwxr-xr-x 5 root root 4.0K Jan  2  2023 .
...
```

Yup, the folder is owned by `root`. It seems like `npm` should actually be run through `nvm`, the Node Version Manager. After installing that, I ran `nvm install node` and now I have a new `npm`:

```console
$ which npm
/home/jack/.nvm/versions/node/v26.15.0/bin/npm
```

Now running `npm i -g sequoia-cli` works and I can run the tool!

```console
$ sequoia --help
sequoia <subcommand>
...
```

Step one is authenticating, which was easy to do by running `sequoia auth`. This
prompted me to generate an app password in Bluesky and... Wait a sec, the docs
actually recommend `sequoia login`, which uses OAuth to generate and refresh
tokens. Ok, I'll delete my app password and continue. Next step is initializing sequoia in my blog:

```console
$ sequoia init
```

This took me through a **bunch** of options to specify things like the directory
that my post content (the Markdown files) live in, the name of the blog, and
some other details. Hopefully I got them right! Next step is to try dry-running
a publish:

```console
$ sequoia publish --dry-run
│
●  Site: https://blog.jackgreenberg.co
│
●  Content directory: content/posts/
│
◇  Found 1 posts
│
●  Skipping 1 draft post
│
◆  All posts are up to date. Nothing to publish.
```

Oh! It did something! But it skipped this post because it's a draft. I guess
I'll just... make it not a draft?

```console
$ sequoia publish --dry-run
│
●  Site: https://blog.jackgreenberg.co
│
●  Content directory: content/posts/
│
◇  Found 1 posts
│
●
│  1 posts to publish:
│
│
│    + ATproto Blogging (new post)
│
●
│  Dry run complete. No changes made.
```

!!!

[There it is
:D](https://atproto.at/uri/at://did:plc:emj5shb7m55aivo7ali4g3lb/site.standard.document/3n4lk3ywk5a2p) It even modified the
front-matter in my Markdown with `atUri:
at://did:plc:emj5shb7m55aivo7ali4g3lb/site.standard.document/3n4lk3ywk5a2p`.
That's so dang cool.

I guess what's left is to... publish the blog post itself?
