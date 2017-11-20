# Component Hierarchy

## General
* App
  * NavBar
  * MainPage
  * Footer

## Session Form
* SessionFormContainer
  * SessionForm

## Login Form
* LoginFormContainer
  * LoginForm

## Home/Photo Feed
* PhotoIndexContainer
  * PhotoIndex (can reuse on profile)
    * PhotoIndexItem

## Profile Page
* UserProfileContainer
  * UserProfileBox
* PhotoIndexContainer
  * PhotoIndex
    * PhotoIndexItem
 
## Show Photo
* PhotoShowContainer
  * PhotoIndexItem

## Upload Photo
* PhotoUploadContainer
  * PhotoUploadBox

