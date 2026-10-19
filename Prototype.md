The prototype is **Pally**, a Discord bot with three tools: Random Pick, Trait Picker and Excuse Generator. It is a live bot that several people use at once with their own Discord accounts. In Discord it appears under the name **Pally**, and all three tools are used in the chat of the **Game** voice channel.

## Try it

Instructions are in the repository README:

- [Try the prototype](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming#try-the-prototype): two ways to use it, with the Discord invite link and what to try in each tool
- [What is real and what is simulated](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming#what-is-real-and-what-is-simulated)

No login details are needed beyond your own Discord account.

## How it behaves

The full description of every tool, including timing, privacy rules and edge cases, is on the [Requirements](Requirements) page. The original screen designs are on the [Designs](Designs) page.

## Source code

| What | Where |
|---|---|
| Bot source and tests | [`discord-example-app/`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/tree/main/discord-example-app) |
| Trait Picker titles and sentences | [`portrait-lines.json`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/blob/main/discord-example-app/portrait-lines.json) |
| Excuse library | [`excuses.json`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/blob/main/discord-example-app/excuses.json) |
| Deployment scripts | [`scripts/`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/tree/main/scripts) |
| CI and deployment workflows | [`.github/workflows/`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/tree/main/.github/workflows) |

## Running and deploying

The bot runs in a Docker container on an AWS EC2 instance. Every push and pull request to `main` runs the automated tests. A deployment is started by hand from GitHub Actions; it runs the tests again, builds the image on the server, replaces the container and checks that it answers.

Steps for running your own copy are in the README under [Run and deploy](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming#run-and-deploy). The detailed server setup is in [`scripts/CICD-EC2.md`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/blob/main/scripts/CICD-EC2.md) and [`scripts/DEPLOY-EC2.md`](https://github.com/qinghuai999/DECO-3500-Team-07-Mermer-Coming/blob/main/scripts/DEPLOY-EC2.md).
