> Ensure you are in prostatecancer.ai directory
1. `docker kill $(docker ps -q)` - kills docker containers aka stops app
2.  `cd models` - change directory to `models` folder
3. `docker-compose build` - build what's in models folder
4. `docker-compose up -d` - run what's in models folder
5. `cd ../` - change directory to parent directory aka go back to main folder
6. `docker-compose build` - build what's in main directory aka all of the app
7. `docker-compose up -d` - run the app