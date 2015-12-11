Don't feel like building? Prebuilt versions are available [here](https://github.com/Phalanxia/Maid-IRC/releases). Prebuilds are intended for production environments only and don't include files not necessary in production.

### Prerequisites

Maid-IRC requires Node.js v4.1.x or newer.

**Note:** Package manager-provided versions may not satisfy this requirement. The [Node.js site](https://nodejs.org/en/download/stable/) provides recent binaries for all the platforms.

#### Building on Debian and derivatives

At the time of writing Debian 8 "jessie" provides Node.js version 0.10.29. You may use nvm, n, nave or download directly from the aforementioned official site to meet the requirements for this app. [npm](https://www.npmjs.com/), which may or may not be packaged with Node.js, is also required.

ICU dev headers are needed to successfully build npm dependencies.

Install the prerequisites:
```bash
$ sudo apt-get install libicu-dev git
```

---

Install grunt-cli:
```bash
$ sudo npm install -g grunt-cli
```

Clone the repository:
```bash
$ git clone https://github.com/Phalanxia/Maid-IRC.git
```

Set the working directory to the freshly obtained copy and install the nodejs dependencies
```bash
$ cd Maid-IRC; npm install
```

Compile .less files:
```bash
$ grunt build:css
```

Compile public JavaScript with babel:
```bash
$ grunt build:js
```

##### Optional:
Generating a production ready zip file
```bash
$ grunt package
```