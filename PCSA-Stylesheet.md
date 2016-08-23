#PCSA Stylesheet

This document brings a series of coding conventions to be used in the PCSA-Android project.

1.  [Naming](#1-naming)
2.  [Formatting](#2-formatting)
3.  [Comentários](#3-comentários)
4.  [Boas práticas](#4-boas-práticas)
5.  [Exceções](#5-exceções)


***

##1. Naming

**1.1 Name of the File**

All the project files should use UpperCamelCase on its name.
```java
//good example
	CustomAlertDialogFragment.java
//bad example
	Customalertdialogfragment.java
	Custom_Alert_Dialog_Fragment.java
	customAlertDialogFragment.java
```

**1.2 Atributes**

The atributes must be written in lowerCamelCase and there should be only one per line. Furthermore, the atributes should not be abbreviated must not have special characters. 
```java
//good example
	private Vibrator vibrator;
	ImageView[] comradesViews;
//bad example
	ImageView[] comrades_views;
	ImageView[] comradesviews;
	ImageView[] ComradesViews;
```
**1.3 Methods & Parameters**

* All methods and parameters should use lowerCamelCase. 
* All methods will have their initial and final parameters without a blank space between them and the parenthesis.
* Any additional parameter will have a blank space after the comma that separate them with the beginning of the following parameter. 
* The methods names should have a name representing what it means, using a action verb.
* After the closing parenthesis there should be a blank space before the opening bracket
```java
//good example
	private EditText findInput(View view) {

	}
	
	protected void onActivityResult(int requestCode, int resultCode, Intent data) {
	
	}
//bad example
	protected void onActivityResult(int requestCode,int resultCode,Intent data) {
	
	}

	protected void onActivityResult(int requestCode, int resultCode, Intent data){
	
	}
```
**1.4 Classes & Interfaces**

For classes and interfaces their name should begin with a capital letter, be in the singular form, and must not be abbreviated. Names composed by multiple words should use the UpperCamelCase and there should not be any other character that is not present in the alphabet.
```java
//good example
	public class Confidentiality {
		// Class code.
	}

	public class CircleOfTrustFragment {
		// Class code.
	}
//bad example
	public class Trustees {
		// Class code.
	}

	public class circleOfTrustFragment{
		// Class code.
	}

	public class CircleofTrustFragment {
		// Class code.
	}
```
**1.5 Acronyms** 

Treat acronyms as a word.
```java
//good example

//bad example

```
**1.6 Constants** 

Constants must be written in SCREAMING_SNAKE_CASE
```java
//good example
	public static final int REQUEST_SELECT_CONTACT = 100;
//bad example
	private static final boolean firstTime = false;
```
##2. Formatting

**2.1 Tabs**

Tabulation must be 4 spaces sized
```java
//good example
	if(comradesViews.length > i) {
		button = comradesViews[i];
	}

//bad example
	if (comradesViews.length > i) {
	  button = comradesViews[i];
	}
```

**2.2 Line Lenght**

The maximum size for a single line is 110 characters. The command should br divided in many lines as necessary to increase the visibility of the code. Instructions that have muktiple lines should be aligned with the '+' operator of the following line and the ones that does not have a '+' operator should follow the tabs rule, using a 4 space size identation to show that the instruction belongs to the line above.
```java
//good example
	contentToPost = getString(R.string.confirmation_message1) + " " 
		+ counter + " " + getString(R.string.confirmation_message3) + " " 
		+ getString(R.string.receive_log);
	CustomAlertDialogFragment customAlertDialogFragment = 
		CustomAlertDialogFragment.newInstance(getString(R.string.no_comrade_title),getString(R.string.no_comrade_msg));

//bad example
	contentToPost = getString(R.string.confirmation_message1)+ " " + counter + " "+ getString(R.string.confirmation_message3) +" " + getString(R.string.receive_log);
	CustomAlertDialogFragment customAlertDialogFragment = CustomAlertDialogFragment.newInstance(getString(R.string.no_comrade_title),getString(R.string.no_comrade_msg));
```

**2.3 Logic Groups**

The logic groups should be separated by a single blank new line.
```java
//good example
	
//bad example
	
```

**2.4 Brackets** 

* Brackets must be open at the same line
* There should be a blank space preceding it, between it and the last caracter of the line
* They must be closed at the sabe position horizontaly where it was opened
* There should always be a opening and closing brackets in every logic group
```java
//good example
	for(String number : numbers) {
            if (!number.isEmpty()) {
                try {
                    sms.sendMultipartTextMessage(number, null, parts, sentIntents, null);
                }
                catch(Exception e) {
                    Toast.makeText(getActivity(), R.string.message_failed + (counter + 1), Toast.LENGTH_LONG).show();
                }
                counter++;
            }
        }

//bad example
	if(counter!=0)
    {
    	// If Code
	}
	else
	{
		// Else Code
	}

	if(counter == 1)
		// If Code
```

**2.6 Operators**

Operators must be preceded and followed by a blank space.

All logic, math and boolean operators should be treated this way, regarding just the `!` operator, when its meaning is the logic NOT. The increment operators should also not be included in this practice, as is not necessary to be in between spaces.

Operators `:`, `?`, `=`, `<`, `>`, `<=`, `>=`, `==`, `+=`, `-=`, `+`, `-`, `*`, `\`
```java
//good example
	
//bad example
	
```
**2.7 Spaces**
There must not be spaces after or before `[`, `]` and `(`. Excluding just the `)` as there must be a space after it when it is written in blocks and is followed by a `{`.

There should not be a space after a method name, `if`, `else if`, `switch`, `for`, `while`, `try`, `catch`.
```java
//good example
	
//bad example
	
```
# 3. Comments

**3.1 ** Os comentários devem ser inicializados pela primeira vez com letra maiúscula e ser finalizando com ponto final para indicar que o comentário chegou ao fim.
```java
//good example
	
//bad example
	
```
**3.2** Para documentar um método ou uma classe, você deve usar o tipo '/ ** e * /.
```java
//good example
	
//bad example
	
```

# 4. Boas práticas

**4.1** Faça um comentário no início do arquivo informando o que o código faz, essa explicação deve ser feita iniciando com letra maiúscula e terminando com ponto final. 
```java
//good example
	
//bad example
	
```

# 5. Exceções