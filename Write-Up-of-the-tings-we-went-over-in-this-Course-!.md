Welcome to the pluralsight-js-dev-env-lesalgadosup wiki!

Javascript Decvelopment Enviornment Write-Up 

Prior to watching this video I was throughly confused on how the Javascript world works.  The only exposure I had before taking this course and assembling this template enviornment 
was doing 'hello worlds' on Microsoft technologies. I was more familiar with server-side code than I was with client-side anything.  This course really helped me figure out exactly what I did not know 
about building applications on JS. 

Here is a list of all the different things I was previously unaware of:
 
- node/npm/git are all downloaded into local filesystem -- their filepaths are put into env variables and thus when you call the vars in the commandline you can run commands written in the target files

- found out about Checklist theory -- there's just so much that goes into javascript code bases that it is recommended you keep a checklist of things so that you don't inadventently miss anything. 

- I learned how to make use of Visual Studio code -- up to this point I had only used VS Code for a few things and I did not know how to use integrated terminal I learned a few shortcuts and improved my typing beacause I had lots of bugs

- Editorconfig -- this is a good plugin to use so that you get consistent code styling across IDE's 

- npm -- I got a better understanding of what npm does and got more comfortable using the command line
 
- package security -- i learned there is a service that checks all packages for security issues as you pull the files down 

- learned about diff server types and how express was in the middle -- I'm still not sure how express is an equivalent to IIS or how it props up and can listen to ports

- there is ways to punch a hole through fire wall and generate a public facing URL that allows you to share progress external of local machine

- you can automate steps done in series by writing npm scripts into package.json at each of the json step names you can affix a pre/post sequence to happen 

- you can embed a security check to your npm script, also you can run npm tasks concurrently

- there are many versions of javascript and browser support for features varies -- thus you need to transpile JS so that you can work with diff settings

- Babel is a type of javascript that transplies to diff js and it exposes newer features 

- you annotate js that will use latest features with babel so that it gets transplied to regular ES

- bundling bundler puts all your seperate js files into one so that the load time is faster in here we used webpack

- we set the application's entry point to index.js in the config file

- source maps get sent along with the page's JS so that when you debug on the browser you can read the js that is bundled into one file

- linters detect "no-no"s and you should configure them with your team, violations should throw warnings or erros depending on preference 

- in this example we defaulted to prsets but you should consider changing them to your own style 

- we then set the package.json to "watch" for every time there was a change so that we would get errors as we typed

- we then made our testing setup which includeded tests/assertions/helper libraries and looked at best places to store test files

- we setup CI on two seperate envs MS and Linux

- we centralized HTTP calls then made mock data 

- went over file organization recommendations

- modified Production build

- split deployment between API and Frontend , and deployed seperately 
