There's a method I think we should remove from the plugin. Please see if you agree.

Typical docker use case:

* docker build - make a new docker image from code/jar file
* docker tag - tag the image if not already named during docker build, optionally including repo URL, repo port, repo name, and tag
* docker push - push that image to a repo

The tag is what determines where the image belongs. If it is tagged with a URL:port it goes there, otherwise to Docker Hub by default. When you push, you don't specify URL or port independently of the tagging. You just give it the string that matches the image you want to push, the same string you used when you tagged the image. If that string contains a URL and port, that's where the image will go. If not, Docker Hub by default.

Confusing terminology around docker:

* docker repo - could refer to the repository URL:port, e.g. Docker Hub (docker.io:443), or the name of the repo, e.g. (kaholoio/kaholo-agent), or BOTH
* docker tag - could refer to just the actual tag, e.g. `latest`, or the full URL:port/repo:tag, e.g. `myrepo.nova-ten.com:8088/hashstrings-0.0.3:latest`

The URL included in the tag is meant to determine which repo a docker image gets pulled from or pushed to, but in our plugin we parameterize that, which makes it confusing. For example if I tag an image "myrepo.nova-ten.com:8088/whatever" and then try to push it to "docker.io"... does that image get pushed to myrepo? or to docker.io? What happens in the plugin is a concatenation and failure - if you specify repo as a parameter, it is not expected that the tag will also include the repo - so you end up with something like "docker.io/myrepo.nova-ten.com:8088/whatever", which is unintelligible to docker.

To add to this confusion what docker would call the "repository", we call as a parameter "Image Name". For example kaholoio/kaholo-agent. If you look on docker hub (https://hub.docker.com/u/kaholoio) this is clearly referred to as one of four repositories. 

here's output from `docker image ls` that illustrates what docker refers to as "repository" vs "tag":
<pre>
REPOSITORY                                                                                TAG                 IMAGE ID       CREATED         SIZE
orchard-services.nova-ten.com:8088/hashstrings-0.0.5b                                     latest              2f867070f075   12 days ago     498MB
alpine                                                                                    latest              e66264b98777   2 weeks ago     5.53MB
kaholoio/kaholo-agent                                                                     2.1.5-cloud         8c3a8ed52e33   4 weeks ago     3.62GB
</pre>

# The question at hand
There is a method originally named "Push Image", currently named "Push Image to Private Repo", and the question is "Should this method exist?"

The method does three things in a single action:
* pulls from docker.io
* retags
* pushes to another repo

I suspect this method was created as a convenience or a customer request, because the use case was exactly that and doing it in a single action is convenient. However, I don't understand why this specific 3-action pipeline should be consolidated into a single method but not the many other potential 3-action pipelines. The most obvious 3-action method that comes to my mind is docker build+tag+push as a single action. Personally I think both of these should be three actions in the pipeline, not a single purpose-built 3-action method.

If this 3-action method should exist, I propose it be renamed "Pull Image from Docker Hub, Retag, and Push to Private Repo". Any shorter name and it becomes ambiguous what the method does. As a 3-action pipeline this is a simple and straight-forward "Pull Image" followed by "Tag Image", followed by "Push Image", which is far easier to understand and configure. Also as a 3-action pipeline you may pull from anywhere, you are not restricted to an anonymous pull from Docker Hub.

But mostly I think this method is too specific and has no reason to exist. What gives me pause is that it already exists... there must be a reason. If we remove this method then pipelines could be broken, and the only fix is to replace a single action with three actions. If we do NOT remove it, then we'll have this arbitrary method "Pull Image from Docker Hub, Retag, and Push to Private Repo" to explain, and no reason to refuse a future requests for myriad additional combo methods.