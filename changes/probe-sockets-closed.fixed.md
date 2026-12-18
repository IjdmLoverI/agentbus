- **A runner in a container with a read-only /proc/sys now offers Copy and
  Sandbox**, with Unix sockets (Docker, ssh-agent) closed. Before, it said srt
  could not start a wall, because srt's wall with Unix sockets open does not
  start there. The runner now tries the wall with Unix sockets closed, as it
  does on an old bubblewrap.
