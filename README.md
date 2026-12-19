# WordPress Post Scheduler

A simple WordPress tool that allows you to reschedule all future posts to publish at a regular interval (two posts per hour), making content scheduling more consistent and manageable.

## Features

- Reschedules all future posts to publish at regular intervals (two per hour)
- Uses London local time (`Europe/London`), including daylight saving time
- Simple one-click implementation from WordPress admin panel
- No configuration needed - just install and use
- Perfect for managing large batches of scheduled content

## Installation

1. Create a new folder called `wordpress-post-scheduler` in your `/wp-content/plugins/` directory
2. Add the `post-scheduler.php` file to this folder
3. Activate the plugin from your WordPress admin panel

## Usage

This updates all scheduled posts in one batch. The plugin uses London time. Check your WordPress time zone and back up your posts before rescheduling. If it is 09:15 in London when you run the scheduler, the first three posts will be scheduled for 10:00, 10:30 and 11:00 in their existing order.

1. After installation, go to "Tools" > "Reschedule Posts" in your WordPress admin panel
2. Click the "Reschedule Posts" button
3. All your future (scheduled) posts will be rescheduled to publish at a rate of two posts per hour

## Requirements

- WordPress 5.0 or higher
- PHP 7.4 or higher
- Access to WordPress admin panel with administrator privileges
- Scheduled (future) posts to reschedule

## Customization

You can modify the scheduling parameters in the code:

- To change the interval, update both `$minutes` and `$hours_to_add` in the scheduling loop
- To change the timezone, modify the `$timezone = new DateTimeZone('Europe/London');` line
- To change the starting time, modify the `$start_time->modify('+1 hour');` line

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

Hostragons Global Limited - https://www.hostragons.com

## Contribution

Contributions, issues, and feature requests are welcome!
