# IMAP 
## Neomutt's IMAP / SMTP Setup

    set realname                 = "Your Name"
    set from                     = "Your E-Mail address"

    set imap_user                = "yourIMAPUserName"
    set imap_pass                = "yourIMAPPassword"
    set folder                   = "imaps://imapservername/"
    set spoolfile                = "+INBOX"
    mailboxes                    "=INBOX" "=Archive" "=Drafts" "=Sent Items" "=Spam" "=Trash"

    set smtp_url                 = "smtp://$imap_user:$imap_pass@smtpserver:port"

    set record                   = "=Sent Items"
    set postponed                = "=Drafts"
    set trash                    = "=Trash"