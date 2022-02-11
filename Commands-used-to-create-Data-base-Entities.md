rails generate model User name:string email:string password:string role:string

rails generate model Officer user:references position:string picture:string bio:text

rails generate model Member user:references attendance_count:string has_paid_dues:boolean

rails generate model Calendar event_id:integer notification_frequency:string

rails generate model Event calendar:references time:datetime location:string link:string is_mandatory:boolean is_recurring:boolean description:text

rails generate model Home slider_image_1:string slider_image_2:string slider_image_3:string slider_image_4:string slider_image_5:string heading:text summary:text

rails generate model AboutUs heading_image:string heading:text about_text:text mission_text:text club_image_1:string club_image_2:string

rails generate model ContactForm name:string email:string company:string message:text date_submitted:string