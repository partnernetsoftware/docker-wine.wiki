## docker_work.sh

docker run -v $PWD:/work/ -w /work -ti scottyhardy/docker-wine $*

### e.g.

sh docker_work.sh wine cmd
python -c "import sys;print(1234);sys.exit()""
