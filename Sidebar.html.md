<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Responsive E-Learning Platform Sidebar</title>
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css" integrity="sha512-9usAa10IRO0HhonpyAIVpjrylPvoDwiPUiKdWk5t3PyolY1cOd4DSE0Ga+ri4AuTroPR5aQvXU9xC6qOPnzFeg==" crossorigin="anonymous" referrerpolicy="no-referrer" />
  <style>
    /* General Styles */
    body {
      margin: 0;
      font-family: sans-serif;
      background-color: #f4f4f4;
    }

    .container {
      display: flex;
      min-height: 100vh; /* Make container full height */
    }

    /* Sidebar Styles */
    .sidebar {
      background-color: #333;
      color: white;
      width: 250px; /* Default sidebar width */
      transition: width 0.3s ease; /* Smooth transition for responsiveness */
      overflow-x: hidden; /* Hide horizontal overflow */
      position: relative; /* For the close button */
    }

    .sidebar.collapsed {
      width: 60px; /* Collapsed sidebar width */
    }

    .sidebar-header {
      padding: 20px;
      text-align: center;
    }

    .sidebar-header h1 {
      margin: 0;
      font-size: 1.5em;
      white-space: nowrap;  /* Prevent text wrapping when sidebar collapses */
      transition: opacity 0.3s ease, visibility 0.3s ease; /* Fade out when collapsed */
    }

    .sidebar.collapsed .sidebar-header h1 {
      opacity: 0;
      visibility: hidden;
    }

    .sidebar-menu {
      list-style: none;
      padding: 0;
      margin: 0;
    }

    .sidebar-menu li {
      padding: 10px 20px;
      cursor: pointer;
      transition: background-color 0.3s ease, padding 0.3s ease; /* Transition padding for collapse */
      position: relative; /* For the arrow icon */
    }

    .sidebar-menu li:hover {
      background-color: #444;
    }

    .sidebar-menu a {
      color: white;
      text-decoration: none;
      display: flex;
      align-items: center;
      white-space: nowrap; /* Prevent text wrapping */
    }

    .sidebar-menu i {
      margin-right: 10px;
      font-size: 1.2em;
    }

    .sidebar-menu span {
      transition: opacity 0.3s ease, visibility 0.3s ease;
    }

    .sidebar.collapsed .sidebar-menu span {
      opacity: 0;
      visibility: hidden;
      position: absolute; /* Hides it completely instead of just moving it */
    }

    .sidebar.collapsed .sidebar-menu i {
      margin-right: 0;
    }

    .sidebar.collapsed .sidebar-menu li {
       padding: 10px 15px; /* Adjust padding for collapsed view */
    }

    /* Close Button */
    .close-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      background: none;
      border: none;
      color: white;
      font-size: 1.5em;
      cursor: pointer;
      padding: 0;
      display: none; /* Initially hidden on larger screens */
    }

    /* Content Area Styles */
    .content {
      flex: 1;
      padding: 20px;
    }

    /* Responsive Design */
    @media (max-width: 768px) {
      .sidebar {
        width: 0; /* Initially hide sidebar on smaller screens */
        overflow: hidden; /* Hide content when collapsed */
      }

      .sidebar.collapsed {
        width: 250px; /* Expand sidebar when collapsed class is added */
      }

      .sidebar.collapsed .sidebar-header h1 {
        opacity: 1;
        visibility: visible; /* Re-enable header on small screens */
      }


      .sidebar.collapsed .sidebar-menu span {
        opacity: 1;
        visibility: visible; /* Re-enable text on small screens */
      }


      .close-btn {
        display: block; /* Show close button on smaller screens */
      }
    }


  </style>
</head>
<body>

  <div class="container">
    <div class="sidebar" id="sidebar">
      <div class="sidebar-header">
        <h1>E-Learning</h1>
      </div>
      <ul class="sidebar-menu">
        <li><a href="#"><i class="fas fa-home"></i><span>Dashboard</span></a></li>
        <li><a href="#"><i class="fas fa-book"></i><span>Courses</span></a></li>
        <li><a href="#"><i class="fas fa-user-graduate"></i><span>Students</span></a></li>
        <li><a href="#"><i class="fas fa-chalkboard-teacher"></i><span>Instructors</span></a></li>
        <li><a href="#"><i class="fas fa-cog"></i><span>Settings</span></a></li>
      </ul>
      <button class="close-btn" id="closeBtn"><i class="fas fa-times"></i></button>
    </div>

    <div class="content">
      <h1>Welcome to the E-Learning Platform</h1>
      <p>This is the main content area.  The sidebar provides navigation to different sections of the platform.</p>
    </div>
  </div>

  <script>
    const sidebar = document.getElementById('sidebar');
    const closeBtn = document.getElementById('closeBtn');

    closeBtn.addEventListener('click', () => {
      sidebar.classList.toggle('collapsed');
    });
  </script>

</body>
</html>