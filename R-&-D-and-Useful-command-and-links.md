# Some useful CMD commands

**Move one directory to another directory**

H:

**This command list directory names are available in current position**

dir

**Move one directory to another directory**

cd xampp/htdocs

# Laravel CRUD Operation

**How to create laravel project**

composer create-project laravel/laravel laravel_demo

**Move to the project directory**

cd laravel_demo


**Configure database to the .env file**

DB_DATABASE=laravel_demo<br>
DB_USERNAME=root<br>
DB_PASSWORD=root<br>

**Error reporting block in php**

ini_set('display_errors', '1');<br>
ini_set('display_startup_errors', '1');<br>
error_reporting(E_ALL);<br>

**Run Laravel project**

php artisan serve

**how to run laravel project without public folder**

Rename server.php in your Laravel root folder to index.php<br>
Copy the .htaccess file from /public directory to your Laravel root folder.

**create database in phpmyadmin**

laravel_demo

**Migrate database**

php artisan migrate

**Now create a custom controller**

php artisan make:controller CustomAuthController

**After add below namespaces**

use Hash;<br>
use Session;<br>
use App\Models\User;<br>
use Illuminate\Support\Facades\Auth;<br>




<?php
namespace App\Http\Controllers;
use Illuminate\Http\Request;
use Hash;
use Session;
use App\Models\User;
use Illuminate\Support\Facades\Auth;
class CustomAuthController extends Controller
{
    public function index()
    {
        return view('auth.login');
    }  
      
    public function customLogin(Request $request)
    {
        $request->validate([
            'email' => 'required',
            'password' => 'required',
        ]);
   
        $credentials = $request->only('email', 'password');
        if (Auth::attempt($credentials)) {
            return redirect()->intended('dashboard')
                        ->withSuccess('Signed in');
        }
  
        return redirect("login")->withSuccess('Login details are not valid');
    }

    public function registration()
    {
        return view('auth.registration');
    }
      
    public function customRegistration(Request $request)
    {  
        $request->validate([
            'name' => 'required',
            'email' => 'required|email|unique:users',
            'password' => 'required|min:6',
        ]);
           
        $data = $request->all();
        $check = $this->create($data);
         
        return redirect("dashboard")->withSuccess('You have signed-in');
    }

    public function create(array $data)
    {
      return User::create([
        'name' => $data['name'],
        'email' => $data['email'],
        'password' => Hash::make($data['password'])
      ]);
    }    
    
    public function dashboard()
    {
        if(Auth::check()){
            return view('dashboard');
        }
  
        return redirect("login")->withSuccess('You are not allowed to access');
    }
    
    public function signOut() {
        Session::flush();
        Auth::logout();
  
        return Redirect('login');
    }
}

https://www.itsolutionstuff.com/post/laravel-8-multi-auth-authentication-tutorialexample.html






