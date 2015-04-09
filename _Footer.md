FROM ubuntu:
# Set the locale, as by default Captvty adds accents in the folders and files downloaded
RUN locale-gen fr_FR.UTF-8  
ENV LANG fr_FR.UTF-8  
ENV LANGUAGE fr_FR:en  
ENV LC_ALL fr_FR.UTF-8 
ENV DEBIAN_FRONTEND noninteractive

RUN apt-get update -y
RUN apt-get install -y python-software-properties software-properties-common
RUN add-apt-repository -y ppa:ubuntu-wine/ppa
RUN dpkg --add-architecture i386
RUN apt-get update -yy 
RUN apt-get install -y wine1.7 winetricks xvfb 
RUN apt-get purge -y python-software-properties && apt-get autoclean -y

# Replace 1002 & 100 with user & group id
RUN useradd -d /home/gg -m -s /bin/bash gg
RUN echo gg:gg | chpasswd
RUN echo 'gg ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers.d/gg
RUN chmod 0440 /etc/sudoers.d/gg
# wine should run under an account not privileged
USER gg
ENV HOME /home/gg
WORKDIR /home/gg 
RUN mkdir /home/gg/Captvty
ENV WINEARCH=win32 
ENV WINEPREFIX=/home/gg/.wine_captvty 
RUN /usr/bin/xvfb-run -s -noreset -a winetricks -q --unattended vcrun2010 dotnet40 gdiplus comctl32 ie8
# get the latest file Captvty123.zip with the version 
RUN version=$(wget -q -O- http://captvty.fr/ | grep -o -m 1 'captvty-.*.zip' | sed 's/captvty-\(.*\).zip/\1/') && wget -O /dev/null http://captvty.fr/ && wget -O /tmp/Captvty.zip http://captvty.fr/?captvty-$version.zip && unzip -d  ~/Captvty /tmp/Captvty.zip && rm /tmp/Captvty.zip
# launch Captvty
CMD WINEDEBUG=fixme-all wine /home/gg/Captvty/Captvty.exe