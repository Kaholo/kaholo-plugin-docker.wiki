Typical docker use case:
    docker build - make a new docker image from code/jar file
    docker tag - name the image if not already named during docker build, optionally including repo URL, repo port, repo name, and tag
    docker push - push that image to a repo

Confusing terminology around docker
    docker repo - could refer to the repository, e.g. Docker Hub (docker.io), or the name of the repo (kaholoio/kaholo-agent)
    docker tag - could refer to just the tag, e.g. `latest`, or the full URL:port/repo:tag, e.g. `myrepo.nova-ten.com:8088/hashstrings-0.0.3:latest`

