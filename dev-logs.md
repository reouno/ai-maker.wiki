# Development logs

Env: macOS 10.14.5

## Setup dev env

Install [nodebrew](https://github.com/hokaccha/nodebrew) that enables to manage multiple versions of Node.js.

```
brew install nodebrew # installed v1.0.1
nodebrew setup
```

Add `export PATH=$HOME/.nodebrew/current/bin:$PATH` in ~/.bashrc.

Install node. The following command install not only node but also npm as well.

```
nodebrew install v11.15.0
nodebrew use v11.15.0
```

Install [yarn](https://yarnpkg.com/en/docs/install#mac-stable).

```
brew install yarn
```

