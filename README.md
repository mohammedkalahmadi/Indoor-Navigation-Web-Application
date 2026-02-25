# Indoor-Navigation-Web-Application
FCIT Indoor Interactive Navigation Map System  An interactive web-based indoor navigation system for the Faculty of Computing and Information Technology (FCIT) at King Abdulaziz University. This system solves student and visitor disorientation inside a complex multi-floor academic building by providing real-time shortest-path navigation through a responsive digital map interface.

# Live Demo  
Website: 
https://fcit-map.vercel.app/  

# Overview
The FCIT building contains 100+ rooms, offices, labs, and facilities distributed across multiple floors. Students often experience delays and frustration when searching for classrooms or faculty offices.

This project provides:
	•	 Interactive SVG floor maps
	•	 Advanced room & facility search
	•	 Shortest-path routing using Dijkstra’s Algorithm
	•	 Fully responsive design (Mobile, Tablet, Desktop)
	•	 Admin panel for managing rooms, paths, and categories

# Core Features

1. Shortest Path Navigation
	•	Graph-weighted routing
	•	Multi-corridor traversal
	•	Edge-case handling
	•	Distance calculation

2. Smart Search
	•	Search by room name or number
	•	Filter by category (Labs, Classrooms, Bathrooms, etc.)
	•	Floor filtering (F1 & F2)
	•	102 total mapped rooms (72 F1, 30 F2)

3. Multi-Floor Support
	•	Seamless switching between floors
	•	Independent graph per floor
	•	Persistent state management

4. Admin Mode
	•	Edit rooms
	•	Modify paths
	•	Update categories dynamically
