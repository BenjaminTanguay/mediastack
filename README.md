# Mediacenter

This mediacenter was taken and adapted from this project: https://github.com/geekau/mediastack/

The idea was simply to reduce the processing and memory power necessary to allow the stack to be run on a smaller computer. I also wanted to simplify the setup so that it would be easier to run and maintain. 

To this end, I removed many of the applications present in the original project. I also added some applications on the side to allow for book management through calibre-web.

If anyone every wants to start from this project, simply follow these steps:

- git clone
- `cp .env.template .env`
- modify .env to contain whatever secrets are needed to run this
- use the restart script to start the project
- if you want the stack to start whenever the computer starts, copy the systemd file in your systemd (generally under /etc/systemd/system/), reload the daemon and start the new service. I didn't automate this bit so google is your friend

Refer yourself to the official documentation for the mediastack, for the arr stacks and for calibre-web for more details about this.
