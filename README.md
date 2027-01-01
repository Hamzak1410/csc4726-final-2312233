Name: Hamza Muhammad Khalid

Registration number: 2312233

Section: C

N: 233

setup.sh
This script sets up the groups sales233 and hr233 along with four user accounts (ali233, sara233, omar233, zara233) inside their matching teams. It also creates shared directories /srv/sales233 and /srv/hr233 with group permissions so outsiders are blocked, and a /srv/backups folder accessible only to root. Running the script more than once is safe and does not damage the setup.

Run: sudo ./setup.sh 233

backup.sh
This script creates a dated .tar.gz backup of the given team folder inside /srv/backups. If you run it without a team name or pass a folder that is missing, it shows an error message and exits.

Run: sudo ./backup.sh sales233

Cron jobs
30 2 * * * /home/hamza/csc4726-final-2312233/backup.sh sales233
30 2 * * * /home/hamza/csc4726-final-2312233/backup.sh hr233
These entries schedule both team folders to be backed up automatically every night at 2:30 am through root's crontab.

On a real office server
On a production server, I would use the 3-2-1 backup strategy: maintain 3 total copies of the data across 2 different storage media, with at least 1 copy stored off-site (for example, in cloud storage). I would also encrypt the backup files, remove old backups on a schedule to save disk space, and set up alerts if a backup job fails.
