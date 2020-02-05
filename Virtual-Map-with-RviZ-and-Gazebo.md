# Objectifs

Faire une simulation de déplacement de robot qui créer un carte de l'environnement simulé qui l'entoure 


***
# Pré-requis

Il faut ROS melodic installé sur ubuntu 18.04 , une carte graphique est nécessaire pour visualiser la simulation


***
# Etapes à suivre 

## Partie 1 : faire tourner la simulation du robot (Gazebo) avec une commande brute (cmd_vel)

***

Gazebo est de base installé avec ROS Melodic.

Dans le dossier home :  git clone -b base https://github.com/richardw05/mybot_ws.git

    • Création dossier mybot_ws (dans home avec la commande mkdir)
    • Création de 3 dossiers (mybot_description, mybot_ gazebo, mybot_control) dans mybot_ws
        ◦ mybot_description spécifie toute la structure du robot sous forme de liens et d'articulations et peut lancer le modèle dans rviz.
        ◦ mybot_gazebo lance le modèle dans l'environnement du gazebo et contient différents mondes de simulation.
        ◦ mybot_control (non utilisé) permet de contrôler les articulations de notre modèle afin qu'il puisse se déplacer.

Nouveau Terminal -> Dans mybot_ws : lancer gazebo
1. Catkin make
2. echo "source ~/mybot_ws/devel/setup.bash" >> ~/.bashrc
3. source ~/.bashrc
4. roslaunch mybot_gazebo mybot_world.launch

Nouveau terminal -> Dans mybot_ws  : permettre de rentrer un cmd_vel en brut -> bouge le robot dans gazebo

                      rostopic pub /cmd_vel geometry_msgs/Twist + “Press Tab”

Nouveau terminal -> Dans mybot_ws : lancer rviz  robot bouge dans gazebo & rviz

roslaunch mybot_description mybot_rviz.launch

                     • Fixed frame : mettre à odom
                     • Bouton Add : « robot model »

(Option) Modifier l’environnement du robot dans gazebo (exemple = willow garage)

                     • “Ctrl+C”  Arrêter gazebo
                     • Aller dans mybot_gazebo/worlds/mybot.world
                     • Décommenter la ligne <include> model//willow garage …
                     • roslaunch mybot_gazebo mybot_world.launch

(Option) Modifier le style du robot 

                     • Aller dans mybot_description/urdf/mybot.gazebo

***

## Partie 2 : rajouter les capteurs sur le robot simulé (sous Gazebo)

Dans home :  git clone -b base_sensors https://github.com/richardw05/mybot_ws.git


Dans le dossier : mybot_ws/src/mybot_description/urdf/mybot.xacro
    • Aller sur le git dans le même dossier
    • Rajouter les lignes <link> & <joint> de la caméra  

Dans /mybot_ws : ./run_gazebo.sh :

    * On peut observer la caméra


Dans le dossier : mybot_ws/src/mybot_description/urdf/mybot.gazebo

    • Aller sur le git dans le même dossier
    • Rajouter la ligne du plugin de la caméra <gazebo reference =  « camera »….>
    • Observer le nom du topic « <imageTopicName>image_raw

Dans /mybot_ws : ./run_gazebo.sh 

    • On peut observer la caméra active 

Nouveau terminal -> dans mybot_ws : rosrun image_view image_view image:=/mybot/camera1/image_raw

    • On peut observer ce que voit la caméra
    • Dans gazebo -> insert object

Dans /mybot_ws : ./run_rviz.sh

    • Add “Robot Model”
    • Add “Camera” (topic /cam)
    • On peut observer la caméra dans rviz



Dans le dossier : mybot_ws/src/mybot_description/urdf/mybot.xacro

    • Aller sur le git dans le même dossier
    • Rajouter les lignes <link> & <joint> du laser  

Dans le dossier : mybot_ws/src/mybot_description

    • Créer le dossier meshes 
    • Dans le dossier /meshes : créer un fichier hokuyo.dae
    • Copier le même fichier que le git

Dans /mybot_ws : ./run_gazebo.sh

    • Observer le dessin du laser

Dans le dossier : mybot_ws/src/mybot_description/urdf/mybot.gazebo

    • Aller sur le git dans le même dossier
    • Rajouter les lignes du plugin du laser <hokuyo….>
    • ATTENTION: enlever ”gpu” 
        ◦ <sensor type="ray" name="head_hokuyo_sensor">
        ◦ <plugin name="gazebo_ros_head_hokuyo_controller" filename="libgazebo_ros_laser.so">

Dans /mybot_ws : ./run_gazebo.sh

    • Observer le laser 
    * Placer un objet et voir que le laser le détecte (en bleu)

Dans /mybot_ws : ./run_rviz.sh

    • Add “Robot Model”
    • Add “Camera” (topic /cam)
    • Add « LaserScan » (topic /laser/scan)  on observe les points formés par le laser (en rouge)

***
## Partie 3 : fonctionnement de la navigation stack 

Suivre le tuto -> http://moorerobots.com/blog/post/3

Créer la map en promenant le robot à l’intérieur de son environnement

    •  installer le package teleop_twist_keyboard 
    • http://wiki.ros.org/teleop_twist_keyboard

Enregistrer la map
Loader la map 
Fixer un point « goal » et observer le robot se déplaçant en évitant l’obstacle

