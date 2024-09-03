* **to build the dockerfile:**  
cd $HOME/IFC2SB  
sudo docker build -t ifc2sb -f add/Dockerfile .

* **inside the container to run the code:**  
cd /opt/ifc2sb/code/build  
./IFC2SB -j8 --graph /mnt/IFCfiles/BIM-ESH-EG.ifc