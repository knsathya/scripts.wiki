Welcome to the scripts wiki!

# Git send email

Its a wrapper script for git-send-email command. This script will help you find the maintainers of the given patch and send email with proper to and from headers.

    usage: git-send-email.py [-h] [-p PATCH_DIR] [--smtp-server SMTP_SERVER]
                             [--from FROM_ADDR] [--to-list TO_LIST [TO_LIST ...]]
                             [--cc-list CC_LIST [CC_LIST ...]]
                             [--reply-to REPLY_TO]

    script used to send kernel patches upstream

    optional arguments:
      -h, --help            show this help message and exit
      -p PATCH_DIR, --patch-dir PATCH_DIR
                            patch directory or patch file
      --smtp-server SMTP_SERVER
                            smtp server address
      --from FROM_ADDR      from email address
      --to-list TO_LIST [TO_LIST ...]
                            to list for this patch list
      --cc-list CC_LIST [CC_LIST ...]
                            cc list for this patch list
      --reply-to REPLY_TO   reply to mail id

