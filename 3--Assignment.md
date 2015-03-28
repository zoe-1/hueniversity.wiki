### Lesson Objectives
* Use Travis CI to automate testing of your project.<br/>
  Read more at: [Travis CI](http://docs.travis-ci.com/user/getting-started/)<br/>
* Learn basics of hapijs testing utility "lab".<br/>
  Read more about lab at: [hapijs / lab](https://github.com/hapijs/lab)
* Use "code" BDD assertion library with "lab".<br/>
  Read more about code at: [hapijs / code ](https://github.com/hapijs/code)
* Learn to use lab and code requiring 100% test coverage and linting with default rules.
* Write basic tests to verify our plugin works.
* Create a standard hapi.js Makefile to make it easy to generate
  testing reports (Example: HTML coverage report).
* Use npm to install new packages and modify your package.json file.

### Contents
1.  [git setup](https://github.com/zoe-1/hueniversity/wiki/3.1-git-setup)
2.  [Configure for Travis](https://github.com/zoe-1/hueniversity/wiki/3.2-Configure-for-Travis)<br/>
2.  [Install Packages Using npm](https://github.com/zoe-1/hueniversity/wiki/3.3-Install-Packages)
2.  Refactor the server.init() method to accept port and callback parameters.<br/>
    The callback() will gracefully handle any error state as well as reference the server object.  <br/>
    Additionally, this callback allows us stop the server when running tests. <br/>
3.  Export init() from ./lib/index.js and invoke the init() from start.js.<br/>
    start.js should be located in the root directory of the project. 
4.  Write test

