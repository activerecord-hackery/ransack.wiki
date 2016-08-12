Enum for payout option
```javascript
  var payoutOption = {
    'Winner Takes All': 'Winner Takes All',
    'Top 3'           : '1st = 50%, 2nd = 30%, 3rd = 20%',
    '2x'              : 'Top 50% Wins 2x Entry',
    '3x'              : 'Top 33 1/3% Wins 3x Entry',
    '5x'              : 'Top 20% Wins 5x Entry',
    '10x'             : 'Top 10% Wins 10x Entry',
    'Matrix'          : 'Based on Final Number of Entries'
  }
```
Enum for currency symbols
```javascript
  var currencySymbols = {
    'gbp' : '£',
    'eur' : '€',
    'usd' : 'USD$',
    'aud' : 'AUD$'
  }
```
Function for setting the payout structure<br/>
For example, Top 3 payout structure will set value to 1st = 50%, 2nd = 30%, 3rd = 20%
```javascript
  function setPayoutStructure (selectedPayout) {
    var payoutStructure ='';
    $.each(payoutOption , function(name, value) {
      if (selectedPayout == name) {
        payoutStructure = value;
      }
    });
    return '\"'+payoutStructure+'\"'
  }
```
Function for setting the guaranteed pot amount with currency<br/>
For example, euro will set to €<br/>
```javascript
  function setGuaranteed_pot (guaranteedPot,currency) {
    var currencySymbol ='';
    $.each(currencySymbols, function(name,symbol){
      if (currency == name){
        currencySymbol = symbol;
      }
    })
    return '\"'+currencySymbol+guaranteedPot+'\"';
  }
```

When multiplayer game form is submited, create a dialog, open it and submit the form
```javascript
  $('form.multiplayer_game').on('submit', function (e) {
    e.preventDefault() //If this method is called, the default action of the event will not be triggered.

    // Set the guaranteed pot amount and payout structure 
    var guaranteedPot = $('#multiplayer_game_guaranteed_pot_major').val();
    var guaranteedPotCurrency = setGuaranteed_pot(guaranteedPot,$('#multiplayer_game_currency_short_name option:selected').text())
    var payoutStructure = setPayoutStructure($('#multiplayer_game_payout option:selected').text());
    var confirmMeg = ''
    
    // Create a confirm message based on guaranteed pot amount
    if (guaranteedPot > 0) {
      confirmMeg = '<div style="text-align: center; margin:50px;">'+
                   'You are about to put a game live that has a guaranteed pot of ' +guaranteedPotCurrency+' '+
                   'and a payout structure of ' +payoutStructure+
                   '<br/><br/>Put this game live</div>'
    }
    else {
      confirmMeg = '<div style="text-align: center; margin:50px;">'+
                   'You are about to put a game live that has no guaranteed pot '+
                   'and has a payout structure of ' +payoutStructure+
                   '<br/><br/>Put this game live</div>'
    }
    
    // Create a dialog
    var $confirmDialog = $(confirmMeg).dialog({
        title   : 'Create a multiplayer game ',
        width   : '500',
        hegiht  : 'auto',
        autoOpen: false,
        open    : function(event, ui) {
          $('.ui-dialog-titlebar-close').hide();
        },
        buttons : {
          'Yes Put Live': function() {
            $(this).dialog('close');
            $('form.multiplayer_game').unbind('submit').submit()
          },
          'Cancel': function() {
            $(this).dialog('close');
            return false;
          }
        }
      });

    //Open the dialog
    $confirmDialog.dialog('open').show();
  })
```
```javascript
