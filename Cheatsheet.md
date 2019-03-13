### Delete all containers & images
    docker rm $(docker ps -a -q) && docker rmi $(docker images -q)

### Build a new image
    docker build -t kyzn/perlbrew-prc .

### A module install is failing? Add this to Dockerfile:
    RUN /root/perl5/perlbrew/bin/cpanm Net::SSLeay && cat /root/.cpanm/work/*/build.log  

### Upload new version
    docker login
    docker push kyzn/perlbrew-prc
    docker logout


    