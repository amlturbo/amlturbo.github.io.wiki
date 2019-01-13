## Setup
Open a terminal and change directories to your blog, e.g.,

### Open your site folder
`
cd ~/Documents/GitHub/amlturbo.github.io
`

The site uses something called Ruby to generate the actual HTML content from your markdown files and the site template. To start this, **open a terminal** and type:

### Start Ruby
`
rvm use 2.6
`

This will tell the Ruby Version Manager (RVM) to use the specific version of Ruby, 2.6, which is installed on your machine. RVM is similar to Anaconda or `virtualenv` for Python.

Next, we need to make sure that Jekyll (The software that generates your site) and bundler are installed. Try:

`
jekyll --version
`

If that doesn't work, run the following command to install them:

`
gem install bundler jekyll
`
### Launch The Test Server
To launch the local test server, which auto-regenerates your site as you make changes and lets you view them from your browser, run

`
bundle exec jekyll serve
`
Once the server starts the terminal will output something like `Server running...` then you can browse to the site. [Click here](http://localhost:4000) or open a new browser tab and navigate to `http://localhost:4000`

### Edit Away
At this point, the server will automatically update pages as you make changes to them. Here are some links to edit different things about the site:
* [Quickstart Guide](https://mmistakes.github.io/minimal-mistakes/docs/configuration/) from the designer, see the links on the left for things like how the template is structured, changing images, etc.
* [Basic Site Properties](https://github.com/amlturbo/amlturbo.github.io/wiki/Basic-Site-Properties) (Name, etc)
* [Links to pages on the site](https://github.com/amlturbo/amlturbo.github.io/wiki/Site-Navigation-(Links-to-other-pages))
* [Adding a post](https://github.com/amlturbo/amlturbo.github.io/wiki/Adding-a-Post-(or-Page))