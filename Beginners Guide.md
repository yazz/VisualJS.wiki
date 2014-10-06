Welcome to the coils wiki!

Coils - Build Neo4j Web Applications
====================================
##Built with Clojurescript, Om and Neo4j


###Demo

http://connecttous.co/connecttous/connecttous.html?livedebug=true

###Quick start

1) Install Neo4j from:

    http://www.neo4j.org/

2) Install and build Coils from Github:

    git clone  https://github.com/zubairq/coils.git  my_new_application
    cd my_new_application
    lein with-profile base cljsbuild clean
    lein with-profile base cljsbuild once

3) Run Neo4j and Coils:

    /neo4j-home-directory/bin/neo4j start
    lein with-profile base ring server

4) To see debug mode open:

    http://127.0.0.1:3000/main.html?livedebug=true

5) To see the connecttous demo application instead use:

    git clone  https://github.com/zubairq/coils.git  my_new_application
    cd my_new_application
    git checkout connecttous
    lein with-profile dev cljsbuild clean
    lein with-profile dev cljsbuild once
    /neo4j-home-directory/bin/neo4j start
    lein with-profile dev ring server
    http://127.0.0.1:3000/connecttous.html?livedebug=true