# IMAP 
## Neomutt's IMAP / SMTP Setup

    set imap_user               = "yourIMAPUserName"
    set imap_pass                = "yourIMAPPassword"
    set folder                   = "imaps://imapservername/"
    set spoolfile                = "+INBOX"
    
    mailboxes =INBOX

    set smtp_url                 = "smtp://$imap_user:$imap_pass@smtpserver:port"