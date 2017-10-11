start game
start ui

listen for keyup{

if guessedLetter is in game.guessedLetters
{
update ui.msg = "Try again sucka"
}
else{
put guessedLetter in game.guessedLetters Array
}


guessedLetter

if(guessedLetter is in lettersInSecretWord){

ui.revealLettersOfCorrectGuesses();
ui.updateAlphabet();

}
else {
game.guesses--;
ui.updateHangcatImage()
ui.updateAlphabet();
}