
Tasks for the near and distant future:

1. GUI 
  i. [x] windows that can be moved and resized
  ii. [ ] drop-down menus
  iii.  [ ] scrollable frames for unlimited text and other things. for this is necessary: 
    a. [ ] frames inside frames with scrolling 
  iv. [x] decorate the windows 
  v. [ ] solve the blurring problem when an image is resized to different proportions when they are used in buttons, drop-down selectors, lists, etc. for this either: 
    a. [ ] simplify elementary widgets, make them out of lines and quads where possible 
    b. [ ] make them out of a collection of smaller details, that connect in such a way that the images hold their proportions
  vi. [ ] scrollable list/table with details and sorting by categories
  vii. [ ] incorporate FreeType/SDL2_ttf so that players can type in any language
  viii. [ ] more graphs / charts, about profits, expenses, etc. 
  ix. [ ] follow the advice given by testers about changing fonts, text colours, shadows
  x. [ ] get rid of ugly windows and make them simpler, like Windows 98
  xi. [ ] make the chat history scrollable
  xii. [ ] add ability to change text colour in rich text
  xiii. [ ] different colours for notifications and player messages
  xiv. [ ] change background to some checkerboard pattern or something timely; this colourful one is unscientific/not serious and gets annoying
  xv. [ ] show supply and demand curves for food, housing, etc., calculated from ability of workers to buy food and housing at current prices etc. (should be a curved line, currently) demand and supply measured in quantity over price
  xvi. [ ] add fixed and variable costs to demand curves for each building to debug/balance visually
  xv. [ ] use drop-down menu
  xvi. [ ] add tabbed views for bl view so it fits on phone

2. Networking 
  i.  [x] matchmaking server
  ii.  [x] synchronization of events by lockstep 
  iii. [ ] voice chat using PortAudio and Speex or some other lib. or without encoder. 
  iv. [ ] dedicated servers for players, so players can run games 24/7 
  v. [ ] ability to join game mid-session 
  vi. [ ] set up persistent (MMO) server where users register, as an additional game mode
  vii. [ ] implement micro purchases in MMO like in Clash of Clans
  viii. [ ] get rid of faulty reconnect/interruption recovery method, as sequence numbers can't be restored in all cases, and if something is lost, a full reconnect and resync is needed any way
  ix. [ ] sync checks and recovery
  x. [ ] add extra "port" number to distinguish between different clients on the same port behind router

3. Modding 
  i. [ ] integrate ObjectScript 
  ii. [ ] rewrite all buildings, units, and GUI in text files
  iii. [ ] add resource file control in multiplayer so that all used files must match between server and clients so that players can't spoil the game for others or accidentally break their own game
  iv. [ ] transfer of new maps and mods after joining multiplayer game like in Counter-Strike
  v. [ ] zip archives for resource files and PhysFS resource manager that loads files from archives as easily as directly from files
  vi. [ ] 7z de/compression
  vii. [ ] embed an open-source cross-platform compiler to turn mod source files in ANSI C into dynamic libraries
  viii. [ ] embed an open-source cross-platform antivirus scanner

4. Gameplay, simulation
  i. [ ] remake everything as it was in the previous version
    a. [ ] allow selling, buying of property
    b. [ ] graphs for building production, consumption history
    c. [ ] allow military actions and declaring war
  ii. [ ] and, make it more fun
  iii. [ ] add military unit formation
  iv. [ ] use more realistic values, timeframes, and measuring units, and in general, to make the simulation more realistic
    a. [ ] add event queue system so that sim can be run over 733x rate
    b. [x] allow 1 sim month to pass in 1 hour or 720x
    c. [ ] allow 1 sim year to pass in 1 hour or 8,760x
    d. [ ] allow 1 sim week to pass in 1 minute or 10,080x
    c. [ ] allow 1 sim month to pass in 1 minute or 43,200x
    d. [ ] allow 1 sim day to pass in 1 second or 86,400x
    e. [ ] allow 1 sim month to pass in 1 second or 108,000x
    f. [ ] allow 1 sim year to pass in 1 minute or 525,600x
  v. [ ] finish minimap
  vi. [ ] finish map editor, triggers, and tutorial
  vii. [ ] bodies of water, and transport/movement across them
  viii. [ ] allow auction/bidding on property, and making, rejecting, accepting proposals
  ix. [ ] show debug/event log for agents
  x. [ ] normal, elastic demand curve for food
  xi. [ ] demolition of buildings, conduits
  xii. [ ] automated aggregation/analysis of data on base level to find laws, principles, and patterns on higher level so that eventually bigger regions can be simulated and at faster speeds and to extract useful tidbits and rules that can be used in other sims
  xiii. [ ] ruthless, theoretically perfect ai hard-coded and trained algorithm
  xiv. [ ] automated testing required for both pattern finding and ai training
  xv. [ ] make trade deals manually or by manager
  xvi. [ ] 4 more consumer goods like clothing, furniture, books, consumer electronics, hygiene and beauty products, toys
  xvii. [ ] building upgrades eg improved manufacturing methods
  xviii. [ ] currency exchange, banks
  iixx. [ ] differentiated products

5. Music, sound effects, and video
  i. [ ] write some techno music
  ii. [ ] make a small intro video
  iii. [ ] options to adjust sound effects volume

6. Code, structure, project, algorithms, data structures
  i. [ ] rewrite everything in C90 and clean up the code 
  ii. [ ] port to iphone, ipad, and android
  iii. [ ] add different language capabilities
  iv. [ ] profile, tune, and optimize everything
  v. [ ] link used libraries as dynamic instead of static
  vi. [ ] use function pointers instead of if statements where possible
  vii. [ ] use libs source code directly
  viii. [ ] finish minimal perfect hash algorithm
  ix. [ ] use mpf for neural training
  x. [ ] dynamic binary tree for path nodes
  xi. [ ] multithread pathfinding
  xii. [ ] phased quit on mobile interruption
  xiii. [ ] translatable text in hard-coded table
  xiv. [ ] shaders hard-coded
  xv. [ ] use extra-data members instead of widget-name for arrangement
  xvi. [ ] don't resize all widgets on each sprite render cache

7. General direction
  i. [ ] make it like Propellerhead Reason, except everything about economics. I like this little program and I like how very stylish it is. lots of different settings. that’s how it should be about economics, with all kinds of taxes, etc. but everything must come together into one, easily understandable, convincing whole. 
  ii. [ ] but for now don’t add anything, but polish it and make a finished product, with minimal functionality. the last %1 of a project is another %99, as the saying goes.
  iii. [ ] allow economic experiments to be set up to test different policies and test ideas, etc. with output graphs and stats
  iv. [ ] allow arbitrary, non-grid, and non-rectangular zoning
  v. [ ] eventually allow 3D globe and Earth-scale maps with options to turn off graphics for high-performance servers (32-core+, large cache, 3 TB RAM+)
  vi. [ ] ...or maybe not, and focus on small, illustrative experiments that demonstrate different patterns, laws, or principles, e.g. using consumer model idea, focus on novelty and elegance
  vii. [ ] rent some powerful server to run the tests for pattern finding and ai training, identify factors, variables, correlations, cause, effect
  viii. [ ] brute force true quantity/price/time supply/demand/cost graphs
  ix. [ ] real-currency mmo with Steam Market selling/trading features and deal-making in chat etc.
  

8. Graphics
  i. [x] finish and integrate the new graphic technique, allowing more than 500 trees to be in the scene, and add depth sorting on the video card at the per-pixel level
  ii. [ ] maybe make the simulation itself three dimensional, and reflect this using the graphic technique
  iii. [ ] rasterization of tile sprites from flat textures, wider variety of terrain, and mixing of different terrains
  iv. [ ] ability for rasterization of buildings, units, and other objects from 3d models during loading, depending on what uses significantly less memory
  v. [ ] fix those road tiles getting covered up by grass
  vi. [ ] make pipelines nicer
  vii. [ ] make coalpow nicer, shorter
  viii. [ ] have rules for how building/property models are generated using BSP and meshes to give a pleasing, unique appearance each time (architecture engine)


