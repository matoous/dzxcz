---
title: "Gear"
layout: "etc"
---

## Software

### Terminal

[Ghostty](https://ghostty.org/) is my current terminal of choice. I went through [Hyper](https://hyper.is/), [iTerm2](https://iterm2.com/), [Kitty](https://sw.kovidgoyal.net/kitty/), and [Wezterm](https://wezfurlong.org/wezterm/) before. Each time sacrificing bit of the features (that I didn't use anyway) in favor of speed. Kitty, Wezterm, and Ghostty both seem on par in performance and I don't have strong preference for one versus the others. At the moment, it's Ghostty, in the future, I might go back to one of the others.

One underestimated factor of programming comfort are fonts. Good fonts strike the right balance of legibility, glyphs, and line-height. I have been using [Berkeley Mono Typeface](https://berkeleygraphics.com/typefaces/berkeley-mono/) since its release, initially doubting whether paying for a font is a justifiable endeavor but it brings me tiny bit of joy whenever I open my terminal ever since.

### Shell

I run [Fish](https://fishshell.com/) shell nowadays, it used to be [Zsh](https://www.zsh.org/) and [Oh My Zsh](https://ohmyz.sh/) prior to that. I use [fzf.fish](https://github.com/PatrickF1/fzf.fish) for searching history, files, and git log, and [fish-abbreviation-tips](https://github.com/Gazorby/fish-abbreviation-tips) to remind me of abbreviations. For prompt, I use a small configuration of [Starship](https://starship.rs/), mostly directory and git information.

### Managing the Setup

[mise](https://mise.jdx.dev/) manages my development tools and their versions. The setup also declares packages, desktop apps, and dotfiles, so most of what makes the laptop mine lives in configuration. I still use [Homebrew](https://brew.sh/) underneath for native packages and apps, but mise is where the authoritative source of all the tools and apps.

### Editor

{{<picture src="images/terminal.png" alt="Screenshot of my previous editor - Helix." caption="My old Helix setup." >}}

[Mitos](https://github.com/mitos-editor/mitos) for almost everything nowadays. It's a fork of [Helix](https://github.com/helix-editor/helix), which I used before, and keeps the selection-first editing, multiple selections, and built-in language server support.

In university we had free licenses for [JetBrain](https://www.jetbrains.com/) products and I used those when I started programming. For editing in terminal I would use [Nano](https://help.ubuntu.com/community/Nano) and avoid it like the plague. As I needed to edit more and more configuration files and sometimes work remotely I decided to learn working with Vim in February 2021. The learning curve is indeed steep but there's certain level of satisfaction in taming the beast. Around that time [LSP](https://microsoft.github.io/language-server-protocol/) and [Tree-Sitter](https://tree-sitter.github.io/tree-sitter/) were becoming the norm, enabling the full IDE experience in Vim at a cost of 600 lines long configuration file.

As with other tools, I started looking into simplifying the setup. I ditched a few plugins, removed all unnecessary configuration, and downsized by Neovim config file to half. That is, until I found Helix.

[Helix](https://github.com/helix-editor/helix) provides similar experience to Vim with one major twist. While in Vim you start with `action` followed by `motion` (e.g. `d3w` to **d**elete 3 **w**ords) Helix follows `selection` -> `action` paradigm inspired by [Kakoune](https://github.com/mawww/kakoune) (if you never header of it, don't worry, I did neither until reading more about Helix). It's striking difference from Vim that takes time to get used to but comes naturally afterward. Second large difference is first-class support for multi-cursor. Where in Vim you would substitute using the `%s/SEARCH/REPLACE/g` command in Helix you select the text (e.g. `%` for whole file), select the pattern in the selection (e.g. `s` followed by the term you are searching for), by confirming the selection you create multiple individual cursor, and you can edit them all at once.

That editing model stayed with me through the move to Mitos. It's hard to go back once you get used to seeing the selection before doing anything to it.

At the moment I am using [Warm Burnout](https://github.com/felipefdl/warm-burnout), with light and dark variants configured in both Mitos and Ghostty.

### Codex

I use [Codex](https://developers.openai.com/codex/cli/) in the terminal for code reviews, refactoring, debugging, and finding my way around unfamiliar codebases.

### Browser

After full circle, going from [Firefox](https://www.mozilla.org/en-US/firefox/new/) to [Safari](https://www.apple.com/safari/) and later to [Arc](https://arc.net/) I am back at the beginning using Firefox as my primary desktop browser. There's not much to it other than _it works_ and it doesn't get into my way.

### Raycast

[Raycast](https://www.raycast.com/) launcher is one of my essentials. I started with [Alfred](https://www.alfredapp.com/) but didn't like its UI and the way of writing extensions. It replaced a lot of other apps I previously depended on.

### iA Writer

For writing posts for this blog and managing [wiki.dzx.cz](https://wiki.dzx.cz) I use [iA Writer](https://ia.net/writer). It's an exceptionally well built writing software that helps me write. Built-in syntax highlight and style checking means one can focus on the content and iA Writer takes care of typos, common clichés, or redundancies.

### Tools

- [HTTPie](https://httpie.org/) for HTTP
- [amber](https://github.com/dalance/amber) for search and replace
- [ast-grep](https://github.com/ast-grep/ast-grep) for searching and changing code by its structure
- [bat](https://github.com/sharkdp/bat) - `cat` alternative with colors and more
- [dive](https://github.com/wagoodman/dive) for exploring docker images
- [doggo](https://github.com/mr-karan/doggo) as a DNS client
- [dua](https://github.com/Byron/dua-cli) to view disk space usage and delete unwanted data
- [eza](https://github.com/eza-community/eza) modern alternative to `ls`
- [fastfetch](https://github.com/fastfetch-cli/fastfetch) for fun
- [fd](https://github.com/sharkdp/fd) for finding files
- [fzf](https://github.com/junegunn/fzf)
- [gh](https://cli.github.com/) for working with GitHub from the terminal
- [git](https://github.com/git/git) for version control obviously.
- [htop](https://htop.dev/) - interactive process viewer
- [hugo](https://github.com/gohugoio/hugo) for static websites
- [imagemagick](https://github.com/ImageMagick/ImageMagick) to manipulate, resize, and convert images
- [jq](https://stedolan.github.io/jq/) for JSON
- [k9s](https://github.com/derailed/k9s) for managing kubernetes stuff
- [kubectx](https://github.com/ahmetb/kubectx) to switch between kube contexts
- [pandoc](https://github.com/jgm/pandoc) for documents and markdown, convert anything to anything
- [pgcli](https://www.pgcli.com/) as a better alternative to the default `psql`
- [procs](https://github.com/dalance/procs) as a more readable `ps`
- [rg](https://github.com/burntSushi/ripgrep) for code search
- [rsync](https://linux.die.net/man/1/rsync) for synchronization between machines
- [trash](https://github.com/ali-rantakari/trash) to not shoot myself in the leg when running `rm`
- [worktrunk](https://worktrunk.dev/) for Git worktree management for parallel AI agent workflows
- [zoxide](https://github.com/ajeetdsouza/zoxide) as a faster `cd`

### Apps

- [1Password](https://1password.com/) for passwords management
- [IINA](https://github.com/iina/iina) for videos
- [Ice](https://github.com/jordanbaird/Ice) - a menu bar manager for MacOS to keep it nice and tidy.- [MonitorControl](https://github.com/MonitorControl/MonitorControl) for controlling external display brightness
- [Obsidian](https://obsidian.md/) for notes and documents
- [OrbStack](https://orbstack.dev/) for running Docker containers locally

## Mac Setup

- [configure TouchID for sudo](https://apple.stackexchange.com/a/306324)
- [optimize for speed](https://github.com/koding88/MacBook-Optimization-Script)

### Other

- *Wallpapers*: [OS9 Walppapers](https://www.arun.is/blog/os9-wallpaper/) by [Arun](https://www.arun.is/)

## Hardware

- [Apple MacBook Pro](https://www.apple.com/macbook-pro-13/)

- [iPhone 13 mini](https://www.apple.com/iphone-13/). I was split on whether to buy 13 or 13 mini when my trusty iPhone 7 stopped working. After some back and forth the decision was made to opt for the smaller model. It's a phone and does the things that all other phones do. It stays charged throughout the day (the previous one didn't), takes great pictures (the limit is currently my artistic sense, not the phone), can navigate me wherever I need.

- [AirPods 3rd generation](https://www.apple.com/airpods-3rd-generation/). For a long time I refrained from buying expensive-_ish_ wireless headphones. I loved the basic Apple airpods that used to be inlcuded in the box. When I broke the last ones that I got with my [iphone 7]() I switched to cheap [Seinheisser XXX](), the reasonale being that I will eventually leave them in a pocket of my running shorts and wash them. Those were only for sports and at work I used their bigger sibling [](). Eventually, when iPods 3 came out, I decided to give them a shot to see how they compare to their wired predecessors that I held so dear and it was a great decision. I can't be bothered by wires again, ever. The sounds quality is stellar compared to what I had before and the Airpods already survived a few beatings (dropped them second week after purchase on a bike at 40 km/h) which is another big plus. For me they strike nice balance between simplicity, sound quality, and price and I most likely won't be migrating to anything else anytime soon.

### Keyboard

Typing on [HHKB Pro Hybrid](https://hhkeyboard.us/hhkb/pro-hybrid) since 2025. The price tag made me reluctant to press the "Order" button but hey, I spend good part of the day programming or writing documents, and good keyboard brings me a joy. I was also afraid of the different layout (no `fn` key and `ctrl` in place of `caps lock`) but it took a day to get used to and in the end feels like significant ergonomics gain. Furthermore, HHKB uses [Topre](https://hhkeyboard.us/blog/topre-switches) switches, unparalleled by any other keyboard I have had before.

## Everyday

### The Bag

Nowadays I use the [Aer Day Pack 3 X-Pac](https://aersf.com/collections/tech-collection/products/day-pack-3-x-pac?country=DE) as my everyday carry. At 14l it's quite a change from the 40l backpack I used before.

Previously I used [Thule Aion 40l](https://www.thule.com/luggage/carry-on-luggage/thule-aion-travel-backpack-40l-_-3204724). Big, sturdy, with room for clothes and shoes for a run after work and groceries on the way home. Before that it was [The Backpack Pro](https://eu.dbjourney.com/collections/backpacks/products/the-backpack-pro) by Db, which wasn't bad but I had my complaints. Thule was an improvement, especially the main pocket not opening on its own when heavily loaded.

### Everyday Carry

- [_Book_]({{< ref "/books" >}}). I Always carry at least one around[^books], most of the time non-fiction books about
  software engineering, economics, statistics, or thinking. Sometimes I also read fiction but I tend to get very excited
  and hooked by the plot and the books don't spend more than 3 days in my bag.
- [Tech Kit](https://bellroy.com/products/tech-kit/looma_viroblock_standard/basalt) by [Bellroy](https://bellroy.com/).
  I would consider this an unnecessary luxury but it works fine and I hope it will last for a long time. As a bonus, it also looks good.
- [TriggerPoint](https://www.tptherapy.com/) [MBX](https://www.tptherapy.com/massage-balls/mbx-massage-ball.html)
  and [MobiPoint](https://www.tptherapy.com/massage-balls/mobipoint-massage-ball.html) massage balls. Perfect small companions
  for recovery. Sometimes I use the MobiPoint to massage my feet even at work, and when needed, it can be used to apply pressure
  to verious stiff areas. Works like a charm.
- Microfiber cloth to clean my glasses.
- Screen wipes to clean my laptop screen.
- [Humangear](https://www.humangear.com/) spork in case I bring a food with me that can't be eaten using the hand.
  In full honestly, all I really need is a spoon but I couln't find a nice travel spoon so spork it is.
- [Nalgene](https://nalgene.com/) 1l bottle to keep hydratated.
- [Landgarten Chocolate Fruits](https://www.landgarten.at/en/product-category/schoko-naschfruechte/)
  bio organic chocolate + fruite snack. I like raspberry and ginger the most. Also, the packages are quite
  small so it never happens that you eat too much.
- [100% Konnor](https://100percent.eu/collections/konnor) sunglasses. I wear perscription glasses most the time
  and when deciding between seeing well versus being shileded from sun I opt for the former rather than later.
  Maybe one day I will get into the habit of using contact lenses also when not doing sports and the sunglasses
  will come in handy.
- [Curaprox Travel Set](http://www.curaproxclub.cz/produkty/curaprox-travel-set-308/) in case I ever forget my hygiene kit or get stuck with just my bag.
  The _forgot_ part happens more frequently than I would like to admit.
  I haven't used the kit yet, which just confirms the rule of _it won't happen if you are prepared_.[^preparedness_paradox]
- [Moleskin Hard Cover A4 notebook](https://www.moleskine.com/en-us/shop/notebooks/the-original/classic-notebook-black-8053853602848.html)
- [Aesop Resurrection Aromatique Hand Balm](https://www.aesop.com/de/en/p/body-hand/hand/resurrection-aromatique-hand-balm/)
- [Fisherman's Friend](https://fishermansfriend.com/en) mints for fresh breath. Most of the time the Raspberry flavour.

## Sports

Some notes after a few years of doing quite a few sports:

- When switching shoes (doesn't matter if running or cycling), don't go all in but alternate with your
  old shoes for at least first 2 weeks. Took me one heel inflammation and one knee inflammation to learn my lesson.
- Sadly, price correlates with quality and good gear costs money. Ideally have friends that work in the industry
  and can get you discounts or tips at least (easier said than done).
- If something works for you (e.g. certain brand of shoes fits you well) there's no reason to experiment, usually that
  ends with more harm than good.

### Running

I tend to keep running shoes for 600km - 1000km depending on their condition.

**Clothing**:

- [Soar Run Trousers](https://global.soarrunning.com/collections/cold-weather/products/mens-run-trouser-black), merino wool-lined trousers for cold weather.
- [Lululemon Surge Lined Short](https://shop.lululemon.com/p/men-shorts/Surge-Short-Liner-6), shorts for any other weather.
- [Ciele M RCDTShirt – Elite](https://cieleathletics.com/eu/product/m-rcdtshirt-elite-ghost/), race t-shirt.
- [Ciele M DBSShort – Elite](https://cieleathletics.com/eu/product/m-dbsshort-elite-shadowcast/), race shorts for races up to the marathon distance.

**Shoes**:

- [Saucony Endorphin Speed 3](https://www.saucony.com/en/endorphin-speed-3/52956M.html).
- [On Running Cloudultra](https://www.on-running.com/en-us/products/cloudultra-fluorite), favourite.
- [Salomon S/LAB Ultra 3](https://www.salomon.com/en-gb/shop-emea/product/s-lab-ultra-3.html), favourite.

{{<details "Retired">}}
- [On Running Cloudflow](https://www.on-running.com/en-us/products/cloudflow)
- [Saucony Triumph 18](https://www.saucony.com/en/triumph-18/44577M.html)
- [Mizuno Wave Rider 25](https://emea.mizuno.com/eu/en/wave-rider-25/J1GC210301.html)
- [Saucony Kinvara 12](https://www.saucony.com/en/kinvara-12/48024M.html), favourite
- [Saucony Endorphin Pro 2](https://www.saucony.com/en/endorphin-pro-2/50611M.html), favourite
- [Nike Zoom Fly 3](https://www.nike.com/running/zoom-fly), good shoe but narrow toe box and it lost the springiness really fast)
{{</details>}}

## Clothing

I am slowly iterating towards have a few brands that have consistently good products that I like. In general I aim for brands with good reputation[^patagonia] [^asket] even if that means paying premium. My woredrobe consistent mostly of plain, logo-less clothing

### T-Shirts

All plain in tame colors, from [Asket](https://www.asket.com/us), [Zagh](https://myzagh.cz/en) (a Czech brand), [Pangaia](https://eu.pangaia.com/), and ocassionally [Zara](https://www.zara.com/). Recently I am a fan of the oversized and skater fit.

### Pants

All my pants at the moment are from [Lululemon](https://shop.lululemon.com/) and specifically two of their models, the _ABC Slim-Fit Pant_ and _Commission Slim-Fit Pant_. I wear size 32" and they are the best fit I have found so far. Event he slim-fit cut fits well for figures with larger quads and don't restrict the movement. I have different colors on rotation and for the hot some weather wear the WovenAir version with perforated fabric.

[^patagonia]: [Patagonia founder just donated the entire company, worth $3 billion, to fight climate change](https://www.cnbc.com/2022/09/14/patagonia-founder-donates-entire-company-to-fight-climate-change.html)
[^asket]: [Asket - Transparency](https://www.asket.com/us/transparency)
[^preparedness_paradox]: [Preparedness Paradox](https://en.wikipedia.org/wiki/Preparedness_paradox)
[^books]: My friends will know that _at least one_ usually means around 5 with the completely invalid argument behind it being "In case I finished one, I want to have a backup". The backup books tend to make themselves known by the weight of the bag.
