When a post is published, Storytime will, by default, immediately send out an email to each active subscriber of your site. Since there's many different ways that developers may want to handle new notifications or email, Storytime provides an `on_publish_with_notifications` hook to handle just about any situation.

### Notable Storytime Methods
There are two notable method that can be used when working with post notifications for Storytime. Both methods will send emails using the views at `app/views/storytime/subscription_mailer/new_post_email.html` and `app/views/storytime/subscription_mailer/new_post_email.text`

> `Storytime::PostNotifier.send_notifications_for(post_id)` - Accepts a post ID. Will send emails to all active subscribers of the site where the post originated from. Uses `mail.deliver` (Rails < 4.2) and `mail.deliver_now` Rails 4.2+) to send email immediately.

> `Storytime::SubscriptionMailer.new_post_email(post, sub)` - Accepts a post and subscription object. Will send a single email to the email of the subscription.

### Examples
* [Scheduled Post Emails using ActiveJob](#scheduled-post-emails-using-activejob)
* [Scheduled Post Emails using whenever](#scheduled-post-emails-using-whenever)

## Scheduled Post Emails using ActiveJob

This method uses ActiveJob, available in Rails 4.2+, to queue a custom job,`StorytimePostNotificationJob`, using a supported queueing backend (i.e. [Sidekiq](http://sidekiq.org/), [Risque](https://github.com/resque/resque/tree/1-x-stable)).

_config/initializers/storytime.rb_
```
config.on_publish_with_notifications = Proc.new do |post|
  wait_until = post.published_at + 1.minute
  StorytimePostNotificationJob.set(wait_until: wait_until).perform_later(post.id)
end
```

_app/jobs/storytime_post_notification_job.rb_
``` app/jobs/storytime_post_notification_job.rb
class StorytimePostNotificationJob < ActiveJob::Base
  queue_as :mailers

  def perform(post_id)
    Storytime::PostNotifier.send_notifications_for(post_id)
  end
end
```

## Scheduled Post Emails using [whenever](https://github.com/javan/whenever)

This method uses [whenever](https://github.com/javan/whenever) to setup a cron job that runs every 5 minutes and checks whether there are any new post notifications that need to be sent out.

_config/initializers/storytime.rb_
``` config/storytime.rb
config.on_publish_with_notifications = Proc.new do |post|
  # Do nothing else... Having this proc block present will prevent Storytime's default behavior (inline emails).
end
```

_config/schedule.rb_
``` config/schedule.rb
every 5.minutes do
  runner "StorytimePosts::Subscriptions.check_posts_and_send_notifications"
end
```

_lib/storytime_posts/subscriptions.rb_
``` lib/storytime_posts/subscriptions.rb
module StorytimePosts
  module Subscriptions
    def self.check_posts_and_send_notifications
      posts = Storytime::Post.published.with_notifications.where(notifications_sent_at: nil)

      return if posts.blank?

      subscribers = Storytime::Subscription.active

      posts.each do |post|
        subscribers.each do |sub|
          mail = Storytime::SubscriptionMailer.new_post_email(post, sub)
          mail.deliver
        end

        post.update_attributes(notifications_sent_at: Time.now)
      end
    end
  end
end
```