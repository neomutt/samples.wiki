procmail - autonomous mail processor
****

    DATE_YEAR_MONTH=`date +'%Y-%m'`
    MAILDIR=$HOME/.maildir
    PMDIR=$HOME/.procmail
    LOGFILE=$PMDIR/accountname.log
    LOGABSTRACT=yes
    VERBOSE=on
    DEFAULT=$MAILDIR/Archiv.${DATE_YEAR_MONTH}.Accountname/

    #####################################################################
    # Mailinglisten Neomutt
    #####################################################################
    
    # Neomutt-Users
    :0
    * ^List-Id:.*neomutt-users-neomutt\.org
    Mailingliste.NeoMutt-Users/
    
    # Neomutt Developers
    :0
    * ^List-Id:.*neomutt-devel-neomutt\.org
    Mailingliste.NeoMutt-Devel/

