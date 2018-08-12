    [retriever]
    type = SimpleIMAPSSLRetriever
    server = imap.server.tld
    username =  username
    password = password
    mailboxes = ("INBOX","Sent Items", "Spam", "Trash", "Sent", "Archive")
    [destination]
    type = MDA_external
    path = /usr/bin/procmail 
    arguments = ("-f", "%(sender)", "~/.procmail/accountname.rc")
    [options]
    verbose = 1
    read_all = false
    delete = false
    message_log = ~/.getmail/log


Delete mails after 7 days `delete_after = 7`


