# ButterKnifeExample

In every Android application, you have to use the findViewById() method for each view in the layout that you want to use in your application's code. But as applications' designs get more complex layouts, the call to this method becomes repetitive and this is where the Butter Knife library comes in.

The Butter Knife library, developer and maintained by Jake Wharton (Square Inc.), has annotations that help developers to instantiate the views from our activity or fragment. It also has annotations to handle events like onClick(), onLongClick(), etc.

# How To Configure Butter Knife

  Open build.gradle at project level and add the following dependency
  
    dependencies {
        classpath 'com.neenbedankt.gradle.plugins:android-apt:1.8'
    }
    
  Open build.gradle(Module:app) (module level) and add the following dependencies;
    
    dependencies {
      compile 'com.jakewharton:butterknife:8.1.0'
      apt 'com.jakewharton:butterknife-compiler:8.1.0'
    }
    
  And apply the plugin:
  
    apply plugin: 'android-apt'
    
# How to Use Butter Knife

   Butter Knife replaces the standard findViewById call with @BindView, followed by a view ID and it automatically casts the corresponding view in the corresponding layout.
       
        @BindView(R.id.imageView) ImageView image;
        @BindView(R.id.button) Button button;
        
   Same with app resources like String, Drawable and dimensions (dimen, value , etc)
       
        @BindString(R.string.title) String title;
        @BindDrawable(R.drawable.sitepoint) Drawable sitepointDrawable;
        @BindColor(R.color.colorPrimary) int primaryColor;
        
   Butter Knife also makes setting event listeners of Android layout Views easy and removes the listeners implementation from the key onCreate and onCreateView methods.
       
        @OnClick(R.id.button)
        public void ButtonClick() {
                //Perform some action
        }
        
   The ViewHolder example of a RecyclerView looks like this 
    
       public class View_Holder extends RecyclerView.ViewHolder {

        @BindView(R.id.cardView)
        CardView cv;
        @BindView(R.id.textView)
        TextView title;
        @BindView(R.id.imageView)
        ImageView imageView;

        View_Holder(View itemView) {
                super(itemView);
                ButterKnife.bind(this, itemView);
        }
        }
        
   Finally you need to call ButterKnife.bind(this) in your onCreate of activity

