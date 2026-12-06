---
title: "Short notes: hosting and git"
description: "Sections: anatomy of a git repo, export stars, porkbun, domain info, SSL, github alternatives, github topics, github ideas (and 1 more). 87 links."
info: "Use when you want the small notes that did not need a page of their own."
category: "reference"
tags: ["hosting", "reference", "self-hosting", "web-hosting", "notes", "web-and-dev"]
concepts: ["anatomy of a git repo", "export stars", "porkbun", "github alternatives", "github topics", "github ideas"]
date generated: "2026-12-05"
date: "2026-12-05"
source-set: "batch-2"
sources: ["llm-raw-1/code/git/anatomy-of-a-git-repo.md (lines 7-60)", "llm-raw-1/code/git/export-stars.md (lines 4-37)", "llm-raw-1/note/porkbun.md (lines 1-44)", "llm-raw-3/collections/dev-tools/github-alternatives.md (lines 7-52)", "llm-raw-3/collections/dev-tools/github-topics.md (lines 6-251)", "llm-raw-3/collections/github/github ideas.md (lines 1-31)"]
aliases: []
related: []
word-count: 1018
draft: false
---

## anatomy of a git repo

<!-- source: llm-raw-1/code/git/anatomy-of-a-git-repo.md (lines 7-60) -->

```yaml
title: Anatomy Of A Git Repo
date: 2026-04-25
tags:
  - github
```

- [url](https://api.github.com/users/jubilancy)
- [html_url](https://github.com/jubilancy)
- [followers_url](https://api.github.com/users/jubilancy/followers)
- [following_url](https://api.github.com/users/jubilancy/following{/other_user})
- [gists_url](https://api.github.com/users/jubilancy/gists{/gist_id})
- [starred_url](https://api.github.com/users/jubilancy/starred{/owner}{/repo})
- [subscriptions_url](https://api.github.com/users/jubilancy/subscriptions)
- [organizations_url](https://api.github.com/users/jubilancy/orgs)
- [repos_url](https://api.github.com/users/jubilancy/repos)
- [events_url](https://api.github.com/users/jubilancy/events{/privacy})
- [received_events_url](https://api.github.com/users/jubilancy/received_events)
- [html_url](https://github.com/jubilancy/index)
- [url](https://api.github.com/repos/jubilancy/index)
- [forks_url](https://api.github.com/repos/jubilancy/index/forks)
- [keys_url](https://api.github.com/repos/jubilancy/index/keys{/key_id})
- [collaborators_url](https://api.github.com/repos/jubilancy/index/collaborators{/collaborator})
- [teams_url](https://api.github.com/repos/jubilancy/index/teams)
- [hooks_url](https://api.github.com/repos/jubilancy/index/hooks)
- [issue_events_url](https://api.github.com/repos/jubilancy/index/issues/events{/number})
- [events_url](https://api.github.com/repos/jubilancy/index/events)
- [assignees_url](https://api.github.com/repos/jubilancy/index/assignees{/user})
- [branches_url](https://api.github.com/repos/jubilancy/index/branches{/branch})
- [tags_url](https://api.github.com/repos/jubilancy/index/tags)
- [blobs_url](https://api.github.com/repos/jubilancy/index/git/blobs{/sha})
- [git_tags_url](https://api.github.com/repos/jubilancy/index/git/tags{/sha})
- [git_refs_url](https://api.github.com/repos/jubilancy/index/git/refs{/sha})
- [trees_url](https://api.github.com/repos/jubilancy/index/git/trees{/sha})
- [statuses_url](https://api.github.com/repos/jubilancy/index/statuses/{sha})
- [languages_url](https://api.github.com/repos/jubilancy/index/languages)
- [stargazers_url](https://api.github.com/repos/jubilancy/index/stargazers)
- [contributors_url](https://api.github.com/repos/jubilancy/index/contributors)
- [subscribers_url](https://api.github.com/repos/jubilancy/index/subscribers)
- [subscription_url](https://api.github.com/repos/jubilancy/index/subscription)
- [commits_url](https://api.github.com/repos/jubilancy/index/commits{/sha})
- [git_commits_url](https://api.github.com/repos/jubilancy/index/git/commits{/sha})
- [comments_url](https://api.github.com/repos/jubilancy/index/comments{/number})
- [issue_comment_url](https://api.github.com/repos/jubilancy/index/issues/comments{/number})
- [contents_url](https://api.github.com/repos/jubilancy/index/contents/{+path})
- [compare_url](https://api.github.com/repos/jubilancy/index/compare/{base}...{head})
- [merges_url](https://api.github.com/repos/jubilancy/index/merges)
- [archive_url](https://api.github.com/repos/jubilancy/index/{archive_format}{/ref})
- [downloads_url](https://api.github.com/repos/jubilancy/index/downloads)
- [issues_url](https://api.github.com/repos/jubilancy/index/issues{/number})
- [pulls_url](https://api.github.com/repos/jubilancy/index/pulls{/number})
- [milestones_url](https://api.github.com/repos/jubilancy/index/milestones{/number})
- [notifications_url](https://api.github.com/repos/jubilancy/index/notifications{?sinceallparticipating})
- [labels_url](https://api.github.com/repos/jubilancy/index/labels{/name})
- [releases_url](https://api.github.com/repos/jubilancy/index/releases{/id})
- [deployments_url](https://api.github.com/repos/jubilancy/index/deployments)
- [git_url](git://github.com/jubilancy/index.git)
- [ssh_url](git@github.com:jubilancy/index.git)
- [clone_url](https://github.com/jubilancy/index.git)
- [svn_url](https://github.com/jubilancy/index)
- [url](https://api.github.com/licenses/mit)

## export stars

<!-- source: llm-raw-1/code/git/export-stars.md (lines 4-37) -->

You'll need a GitHub personal access token with `starred` scope first. Then:

```bash
GH_TOKEN={TOKEN} && curl -s -H "Authorization: token $GH_TOKEN" -H "Accept: application/vnd.github+json" "https://api.github.com/user/starred?per_page=100" | python3 -c "
import sys, json
repos = json.load(sys.stdin)
lines = ['# GitHub Starred Repos\n']
for r in repos:
    lines.append(f\"- [{r['full_name']}]({r['html_url']}) — {r['description'] or ''}\")
open('stars.md', 'w').write('\n'.join(lines))
print(f'Saved {len(repos)} stars to stars.md')
"
```

That exports first. Then to unstar after confirming the file looks good:

```bash
GH_TOKEN={TOKEN} && curl -s -H "Authorization: token $GH_TOKEN" "https://api.github.com/user/starred?per_page=100" | python3 -c "
import sys, json, urllib.request
repos = json.load(sys.stdin)
for r in repos:
    req = urllib.request.Request(f\"https://api.github.com/user/starred/{r['full_name']}\", method='DELETE')
    req.add_header('Authorization', 'token $GH_TOKEN')
    req.add_header('Accept', 'application/vnd.github+json')
    urllib.request.urlopen(req)
    print(f\"Unstarred {r['full_name']}\")
"
```

it is split intentionally so you can verify how `stars.md` looks right before the unstar runs. If you have more than 100 stars the `per_page=100` cap will truncate.

## porkbun

<!-- source: llm-raw-1/note/porkbun.md (lines 1-44) -->

porkbun products  
[Domain Names](https://porkbun.com/products/domains)  
[Greatest Deals](https://porkbun.com/products/deals)  
[Local Marketplace](https://porkbun.com/marketplace)  
[Local Auctions](https://porkbun.com/auctions)  
[3rd Party Aftermarket](https://porkbun.com/aftermarket)  
[Web Hosting](https://porkbun.com/products/web_hosting)  
[Link In Bio](https://porkbun.com/products/webhosting/managedLinks)  
[Articulation Sitebuilder](https://porkbun.com/products/webhosting/articulation)  
[Cloud WordPress](https://porkbun.com/products/webhosting/cloudWordPress)  
[cPanel Hosting](https://porkbun.com/products/webhosting/cPanelHosting)  
[Static Hosting](https://porkbun.com/products/webhosting/secureStaticHosting)  
[Easy PHP](https://porkbun.com/products/webhosting/managedPHP)  
[Email Hosting](https://porkbun.com/products/email)  
[WHOIS Privacy](https://porkbun.com/products/whois_privacy)  
[DNS Management](https://porkbun.com/products/dns_management)  
[SSL Certificates](https://porkbun.com/products/ssl)  
[Email Forwarding](https://porkbun.com/products/email_forwarding)  
[URL Forwarding](https://porkbun.com/products/url_forwarding)  
[Domain Transfer](https://porkbun.com/transfer)  
[Handshake Names](https://porkbun.com/handshake)  
[API Access](https://porkbun.com/api/json/v3/documentation)  

### domain info
### SSL

Certificate Details  

**Issuer:** R13  
**Created On:** Sun, 05 Oct 2025 18:06  
**Expires On:** Sat, 03 Jan 2026 18:06  
**Auto Renew:** Always On  
**Domains:** \*.eliana.lol, eliana.lol  
[Options](https://porkbun.com/account/ssl/eliana.lol#)  

[https://porkbun.com/awesome](https://porkbun.com/awesome)  
[https://porkbun.com/account/api](https://porkbun.com/account/api)  

[https://docs.github.com/en/pages](https://docs.github.com/en/pages)  
[https://kb.porkbun.com/article/68-how-to-edit-dns-records](https://kb.porkbun.com/article/68-how-to-edit-dns-records)

## github alternatives

<!-- source: llm-raw-3/collections/dev-tools/github-alternatives.md (lines 7-52) -->

```yaml
title: GitHub Alternatives
tags:
  - lists
  - dev-tools
```

- GitHub
- GitLab
- Bitbucket
- Azure
- https://sr.ht/
- https://www.openhub.net/p/mysql
- https://bitbucket.org/
- https://bitbucket.org/account/signup/
- https://codeberg.org/
- https://git.disroot.org/
- https://cookiepedia.co.uk/giving-consent-to-cookies
- https://www.alternativeto.com/
- https://marketplace.atlassian.com/addons/app/bitbucket
- https://github.com/
- https://github.com/FreeCodeCamp/wiki/blob/master/Pull-Request-Contribute.md
- https://github.com/rapid7/metasploit-framework
- https://github.com/cuckoosandbox/cuckoo
- https://gitlab.com/
- https://about.gitlab.com/
- https://about.gitlab.com/applications/
- https://about.gitlab.com/integrations/
- https://www.onetrust.com/products/cookie-consent/
- GitLab
- Bitbucket
- Beanstalk
- SourceForge
- Gitea
- CloudBees
- Launchpad
- GitBucket
- AWS CodeCommit
- Apache Allura
- Codegiant
- GitHub: The Giant on the Hill
- GitLab: The Enterprise Powerhouse
- Bitbucket: The Atlassian Native
- SourceHut: Minimalism for the Hardcore
- Gitea: Lightweight and Self-Hosted
- Codeberg: Community Over Corporations
- Other Worthwhile Mentions
- Other Worthwhile Mentions
- Azure Repos: If you’re already deep into the Microsoft ecosystem, Azure Repos makes sense. It plugs right into Azure DevOps and works well for enterprise workflows. Microsoft itself uses it internally.
- AWS CodeCommit: Amazon’s answer to hosted Git. It’s integrated with AWS IAM, which makes it secure and flexible if your infrastructure is already AWS-heavy. Used by plenty of AWS-native companies that don’t want to leave the ecosystem.
- Phorge: The community fork of Phabricator, which was sunset a while ago. Phorge keeps the spirit alive for teams that still rely on those tools. It’s niche, but if you’re coming from that world, it’s worth checking out.

## github topics

<!-- source: llm-raw-3/collections/dev-tools/github-topics.md (lines 6-251) -->

```yaml
tags:
  - lists
  - dev-tools
```

https://awesome.ecosyste.ms/lists?topic=adversarial-attack-and-defense
https://awesome.ecosyste.ms/lists?topic=agent-skills
https://awesome.ecosyste.ms/lists?topic=agentic-skills
https://awesome.ecosyste.ms/lists?topic=ai
https://awesome.ecosyste.ms/lists?topic=ai-agent-skills
https://awesome.ecosyste.ms/lists?topic=ai-agents
https://awesome.ecosyste.ms/lists?topic=ai-coding
https://awesome.ecosyste.ms/lists?topic=ai-image-generation
https://awesome.ecosyste.ms/lists?topic=ai-prompts
https://awesome.ecosyste.ms/lists?topic=ai-workflows
https://awesome.ecosyste.ms/lists?topic=angular
https://awesome.ecosyste.ms/lists?topic=angular-components
https://awesome.ecosyste.ms/lists?topic=animation
https://awesome.ecosyste.ms/lists?topic=ant-design
https://awesome.ecosyste.ms/lists?topic=antd
https://awesome.ecosyste.ms/lists?topic=antigravity
https://awesome.ecosyste.ms/lists?topic=antigravity-skills
https://awesome.ecosyste.ms/lists?topic=archive
https://awesome.ecosyste.ms/lists?topic=assistants
https://awesome.ecosyste.ms/lists?topic=audio-editing
https://awesome.ecosyste.ms/lists?topic=automatic1111
https://awesome.ecosyste.ms/lists?topic=automation
https://awesome.ecosyste.ms/lists?topic=awesome
https://awesome.ecosyste.ms/lists?topic=awesome-iot
https://awesome.ecosyste.ms/lists?topic=awesome-list
https://awesome.ecosyste.ms/lists?topic=awesome-lists
https://awesome.ecosyste.ms/lists?topic=awesome-python
https://awesome.ecosyste.ms/lists?topic=awesome-rxswift
https://awesome.ecosyste.ms/lists?topic=awesome-solana
https://awesome.ecosyste.ms/lists?topic=aws
https://awesome.ecosyste.ms/lists?topic=azure
https://awesome.ecosyste.ms/lists?topic=azure-iot
https://awesome.ecosyste.ms/lists?topic=blockchain
https://awesome.ecosyste.ms/lists?topic=books
https://awesome.ecosyste.ms/lists?topic=boot
https://awesome.ecosyste.ms/lists?topic=bootstrap
https://awesome.ecosyste.ms/lists?topic=bootstrap-admin-theme
https://awesome.ecosyste.ms/lists?topic=bootstrap-library
https://awesome.ecosyste.ms/lists?topic=bootstrap4
https://awesome.ecosyste.ms/lists?topic=bytedance
https://awesome.ecosyste.ms/lists?topic=c
https://awesome.ecosyste.ms/lists?topic=cairo
https://awesome.ecosyste.ms/lists?topic=canvas
https://awesome.ecosyste.ms/lists?topic=chatgpt
https://awesome.ecosyste.ms/lists?topic=ci-cd
https://awesome.ecosyste.ms/lists?topic=claude-code
https://awesome.ecosyste.ms/lists?topic=claude-code-skills
https://awesome.ecosyste.ms/lists?topic=cloud
https://awesome.ecosyste.ms/lists?topic=cmp
https://awesome.ecosyste.ms/lists?topic=code-assistants
https://awesome.ecosyste.ms/lists?topic=code4lib
https://awesome.ecosyste.ms/lists?topic=communication-efficiency
https://awesome.ecosyste.ms/lists?topic=component-library
https://awesome.ecosyste.ms/lists?topic=components
https://awesome.ecosyste.ms/lists?topic=composemultiplatform
https://awesome.ecosyste.ms/lists?topic=computation-efficiency
https://awesome.ecosyste.ms/lists?topic=computer-vision
https://awesome.ecosyste.ms/lists?topic=containers
https://awesome.ecosyste.ms/lists?topic=continual-learning
https://awesome.ecosyste.ms/lists?topic=courses
https://awesome.ecosyste.ms/lists?topic=cryptography
https://awesome.ecosyste.ms/lists?topic=csharp
https://awesome.ecosyste.ms/lists?topic=css
https://awesome.ecosyste.ms/lists?topic=cuda
https://awesome.ecosyste.ms/lists?topic=cybersecurity
https://awesome.ecosyste.ms/lists?topic=data-science
https://awesome.ecosyste.ms/lists?topic=decentralized-federated-learning
https://awesome.ecosyste.ms/lists?topic=deep
https://awesome.ecosyste.ms/lists?topic=deep-learning
https://awesome.ecosyste.ms/lists?topic=defi
https://awesome.ecosyste.ms/lists?topic=developer-tools
https://awesome.ecosyste.ms/lists?topic=devops
https://awesome.ecosyste.ms/lists?topic=digital-scholarship
https://awesome.ecosyste.ms/lists?topic=distributed-optimization
https://awesome.ecosyste.ms/lists?topic=donet-core
https://awesome.ecosyste.ms/lists?topic=dotnet
https://awesome.ecosyste.ms/lists?topic=drawings
https://awesome.ecosyste.ms/lists?topic=education
https://awesome.ecosyste.ms/lists?topic=ethereum
https://awesome.ecosyste.ms/lists?topic=evm
https://awesome.ecosyste.ms/lists?topic=exercises
https://awesome.ecosyste.ms/lists?topic=federated-learning
https://awesome.ecosyste.ms/lists?topic=finding-aids
https://awesome.ecosyste.ms/lists?topic=framework
https://awesome.ecosyste.ms/lists?topic=free
https://awesome.ecosyste.ms/lists?topic=free-resources
https://awesome.ecosyste.ms/lists?topic=free-tutorials
https://awesome.ecosyste.ms/lists?topic=gallery
https://awesome.ecosyste.ms/lists?topic=games
https://awesome.ecosyste.ms/lists?topic=gemini
https://awesome.ecosyste.ms/lists?topic=gemini-ai
https://awesome.ecosyste.ms/lists?topic=generative-ai
https://awesome.ecosyste.ms/lists?topic=getvm
https://awesome.ecosyste.ms/lists?topic=go
https://awesome.ecosyste.ms/lists?topic=golang
https://awesome.ecosyste.ms/lists?topic=google-gemini
https://awesome.ecosyste.ms/lists?topic=google-material
https://awesome.ecosyste.ms/lists?topic=gpt-image
https://awesome.ecosyste.ms/lists?topic=gpt-image-1-5
https://awesome.ecosyste.ms/lists?topic=graphics
https://awesome.ecosyste.ms/lists?topic=gwt
https://awesome.ecosyste.ms/lists?topic=gwt-boot
https://awesome.ecosyste.ms/lists?topic=hands-on
https://awesome.ecosyste.ms/lists?topic=healthcare
https://awesome.ecosyste.ms/lists?topic=hierarchical-federated-learning
https://awesome.ecosyste.ms/lists?topic=hugo
https://awesome.ecosyste.ms/lists?topic=iif
https://awesome.ecosyste.ms/lists?topic=image
https://awesome.ecosyste.ms/lists?topic=image-generation
https://awesome.ecosyste.ms/lists?topic=incentive-mechanism
https://awesome.ecosyste.ms/lists?topic=indonesia
https://awesome.ecosyste.ms/lists?topic=ios-animation
https://awesome.ecosyste.ms/lists?topic=iot
https://awesome.ecosyste.ms/lists?topic=iot-application
https://awesome.ecosyste.ms/lists?topic=iot-cloud
https://awesome.ecosyste.ms/lists?topic=iot-device
https://awesome.ecosyste.ms/lists?topic=iot-platform
https://awesome.ecosyste.ms/lists?topic=javascript
https://awesome.ecosyste.ms/lists?topic=jekyll
https://awesome.ecosyste.ms/lists?topic=jobs
https://awesome.ecosyste.ms/lists?topic=jquery
https://awesome.ecosyste.ms/lists?topic=jsinterop
https://awesome.ecosyste.ms/lists?topic=junior
https://awesome.ecosyste.ms/lists?topic=kendo-ui
https://awesome.ecosyste.ms/lists?topic=kmp
https://awesome.ecosyste.ms/lists?topic=kmp-library
https://awesome.ecosyste.ms/lists?topic=kotlin
https://awesome.ecosyste.ms/lists?topic=kotlinmultiplatform
https://awesome.ecosyste.ms/lists?topic=kusama
https://awesome.ecosyste.ms/lists?topic=kusama-network
https://awesome.ecosyste.ms/lists?topic=labex
https://awesome.ecosyste.ms/lists?topic=layer2
https://awesome.ecosyste.ms/lists?topic=learning
https://awesome.ecosyste.ms/lists?topic=library
https://awesome.ecosyste.ms/lists?topic=linux
https://awesome.ecosyste.ms/lists?topic=machine
https://awesome.ecosyste.ms/lists?topic=machine-intelligence
https://awesome.ecosyste.ms/lists?topic=machine-learning
https://awesome.ecosyste.ms/lists?topic=mev
https://awesome.ecosyste.ms/lists?topic=mithriljs
https://awesome.ecosyste.ms/lists?topic=mooc
https://awesome.ecosyste.ms/lists?topic=multilingual
https://awesome.ecosyste.ms/lists?topic=nano-banana
https://awesome.ecosyste.ms/lists?topic=nano-banana-2
https://awesome.ecosyste.ms/lists?topic=nano-banana-pro
https://awesome.ecosyste.ms/lists?topic=networking
https://awesome.ecosyste.ms/lists?topic=nodejs
https://awesome.ecosyste.ms/lists?topic=opencv
https://awesome.ecosyste.ms/lists?topic=playground
https://awesome.ecosyste.ms/lists?topic=polkadot
https://awesome.ecosyste.ms/lists?topic=polkadot-development
https://awesome.ecosyste.ms/lists?topic=polkadot-js
https://awesome.ecosyste.ms/lists?topic=programming
https://awesome.ecosyste.ms/lists?topic=projects
https://awesome.ecosyste.ms/lists?topic=prompt
https://awesome.ecosyste.ms/lists?topic=prompt-engineering
https://awesome.ecosyste.ms/lists?topic=prompts
https://awesome.ecosyste.ms/lists?topic=python
https://awesome.ecosyste.ms/lists?topic=python3
https://awesome.ecosyste.ms/lists?topic=quantum-computing
https://awesome.ecosyste.ms/lists?topic=quantum-machine-learning
https://awesome.ecosyste.ms/lists?topic=quantum-neural-networks
https://awesome.ecosyste.ms/lists?topic=react
https://awesome.ecosyste.ms/lists?topic=reinforcement-learning
https://awesome.ecosyste.ms/lists?topic=reinforcement-learning-algorithms
https://awesome.ecosyste.ms/lists?topic=rust
https://awesome.ecosyste.ms/lists?topic=rxswift
https://awesome.ecosyste.ms/lists?topic=security
https://awesome.ecosyste.ms/lists?topic=software-development
https://awesome.ecosyste.ms/lists?topic=solana
https://awesome.ecosyste.ms/lists?topic=solana-documentation
https://awesome.ecosyste.ms/lists?topic=solana-resources
https://awesome.ecosyste.ms/lists?topic=stable-diffusion
https://awesome.ecosyste.ms/lists?topic=stable-diffusion-webui
https://awesome.ecosyste.ms/lists?topic=stable-diffusion-webui-plugin
https://awesome.ecosyste.ms/lists?topic=substrate
https://awesome.ecosyste.ms/lists?topic=swr
https://awesome.ecosyste.ms/lists?topic=tools
https://awesome.ecosyste.ms/lists?topic=tutorials
https://awesome.ecosyste.ms/lists?topic=variational-quantum-circuit
https://awesome.ecosyste.ms/lists?topic=vue
https://awesome.ecosyste.ms/lists?topic=vue-compostion-api
https://awesome.ecosyste.ms/lists?topic=vue-hook
https://awesome.ecosyste.ms/lists?topic=vue-hooks
https://awesome.ecosyste.ms/lists?topic=vue-hooks-library
https://awesome.ecosyste.ms/lists?topic=vue-swr
https://awesome.ecosyste.ms/lists?topic=vue-use
https://awesome.ecosyste.ms/lists?topic=web
https://awesome.ecosyste.ms/lists?topic=web-graphics
https://awesome.ecosyste.ms/lists?topic=web-pages
https://awesome.ecosyste.ms/lists?topic=webgl
https://awesome.ecosyste.ms/lists?topic=website

https://github.com/topics/markdown
https://github.com/topics/crawler
https://github.com/topics/scraper
https://github.com/topics/ai
https://github.com/topics/html-to-markdown
https://github.com/topics/web-crawler
https://github.com/topics/scraping
https://github.com/topics/web-scraper
https://github.com/topics/web-scraping
https://github.com/topics/data-extraction
https://github.com/topics/webscraping
https://github.com/topics/web-data-extraction
https://github.com/topics/ai-agents
https://github.com/topics/web-search
https://github.com/topics/ai-search
https://github.com/topics/web-data
https://github.com/topics/llm
https://github.com/topics/ai-crawler
https://github.com/topics/ai-scraping
https://github.com/topics/github
https://github.com/topics/github-pages
https://github.com/topics/mustache
https://github.com/topics/mustache-templates
https://github.com/topics/readme-md
https://github.com/topics/readme-generator
https://github.com/topics/readme-profile
https://github.com/topics/readme
https://github.com/topics/readme-badges
https://github.com/topics/readme-card
https://github.com/topics/readme-profile
https://github.com/topics/readme-stats
https://github.com/topics/github-pages#:~:text=academicpages%20%2F%20academicpages.github.io,Markdown%20for%20personal%2C%20portfolio%2Dbased%20websites.
https://github.com/topics/knowledge-base?o=desc&s=forks
https://github.com/topics/github-pages#:~:text=academicpages
https://github.com/topics/github-pages
https://github.com/topics/pixiv
https://github.com/topics/kemono
https://github.com/topics/gallery
https://github.com/topics/deviantart
https://github.com/topics/danbooru
https://github.com/topics/google-search-scraper
https://github.com/topics/google-search-api
https://github.com/topics/rss-reader
https://github.com/topics/goodreads-shelves
https://github.com/topics/goodreads
https://github.com/topics/github-profile-trophy
https://github.com/topics/gists
https://github.com/topics/bookmarklets
https://github.com/topics/bookmark
https://github.com/topics/binary-manager
https://github.com/topics/bin?l=javascript

## github ideas

<!-- source: llm-raw-3/collections/github/github ideas.md (lines 1-31) -->

[GitHub README Stats Generator](https://gh-stats-gen.vercel.app/)  
[GitHub Readme Streak Stats Demo](https://streak-stats.demolab.com/demo/)  
[readme-generator · GitHub Topics](https://github.com/topics/readme-generator)  
[readme-stats · GitHub Topics](https://github.com/topics/readme-stats)  
[Custom Icon Badges](https://custom-icon-badges.demolab.com/)  
[Simple Icons](https://github.com/simple-icons/)  
[jubilancy (ellie)](https://github.com/jubilancy)

### The 10 Best Alternatives to GitHub in 2025
1. GitLab
2. Bitbucket
3. OneDev
4. Gogs
5. Codeberg
6. Radicle
7. Gitea
8. Google Cloud Source Repositories
9. AWS CodeCommit
10. Launchpad (by Canonical)
11. Migrate a repository only from any Git service.
12. Migrate data from code.onedev.io or other OneDev instances.
13. Migrate data from codebasehq.com.
14. Migrate data from codeberg.org or other Forgejo instances.
15. Migrate data from GitBucket instances.
16. Migrate data from gitea.com or other Gitea instances.
17. Migrate data from github.com or GitHub Enterprise server.
18. Migrate data from gitlab.com or other GitLab instances.
19. Migrate data from notabug.org or other Gogs instances.
20. Migrate data from pagure.io or other Pagure instances.
