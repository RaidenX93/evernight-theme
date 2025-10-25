# evernight-theme
/* Evernight Theme - Honkai: Star Rail Inspired */
:root {
  --background-primary: #0D0C1D;
  --background-secondary: #13122A;
  --background-tertiary: #1A1833;
  --background-floating: #1E1B3A;
  --text-normal: #D8CFFE;
  --text-muted: #8C84B6;
  --text-link: #9A7BCE;
  --text-link-hover: #C8A8FF;
  --brand-experiment: #5E4B8B;
  --mention-background: rgba(154, 123, 206, 0.1);
  --mention-foreground: #C8A8FF;
  --scrollbar-thin-thumb: #5E4B8B;
  --scrollbar-auto-thumb: #5E4B8B;
  --scrollbar-auto-track: #0D0C1D;
}

/* Smooth glow effects */
.theme-dark {
  background: linear-gradient(145deg, #0D0C1D, #1A1833);
  color: var(--text-normal);
}

a {
  color: var(--text-link);
  transition: color 0.2s ease;
}
a:hover {
  color: var(--text-link-hover);
}

/* Optional glowing borders for messages */
.message-2CShn3 {
  border-left: 2px solid rgba(154, 123, 206, 0.3);
  transition: border-color 0.3s;
}
.message-2CShn3:hover {
  border-left-color: #C8A8FF;
}
