#### Bước 0: Có một project Rails (Rails 5.2 hoặc Rails 6 đều đc)
  - `carrierwave` là một gem giúp hỗ trợ upload hình ảnh, video, mp3 ...


#### Bước 1: Cài đặt gem [`carrierwave`](https://github.com/carrierwaveuploader/carrierwave)
  - Vào trong `gemfile`, thêm 1 dòng để add gem
    ```ruby
    gem 'carrierwave', '~> 2.0'
    ```
  - Install gem bằng cách chạy lệnh `bundle` hoặc `bundle install`


#### Bước 2: Tạo 1 uploader (về cơ bản là 1 class đặc biệt hỗ trợ cho việc upload)
  - Tạo một uploader
    ```ruby
    rails generate uploader Image
    # File này sẽ được tạo ra ở app/uploaders/image_uploader.rb
    ```
  - Mở file sẽ thấy code bên dưới
    ```ruby
    class ImageUploader < CarrierWave::Uploader::Base
       storage :file # nếu để file thì ảnh được upload sẽ được lưu tại máy, nằm trong thư mục `/public`
    end
    ```

#### Bước 3: Cấu hình để uploader làm việc với 1 model
  - Tạo 1 column mới cho 1 model để lưu link file được upload
    ```bash
     # Giả sử ta đã có model Book, ta cần thêm 1 column mới dạng string (tên column bất kỳ, ko nhất thiết là tên uploader)
     rails g migration add_image_to_books image:string
     rails db:migrate
    ```
  - "Gắn" uploader vào một model
    ```ruby
    class Book < ActiveRecord::Base
      # Lưu ý, :image là tên column, ImageUploader là tên uploader
      # 1 hình  
      mount_uploader :image, ImageUploader
    end
    ```

#### Bước 4: Cách upload file trong rails
  - Giả sử model Book có 2 thuộc tính: `name:string` và `image:string`, để tạo một book mới ta chỉ cần dùng như tạo 1 model bình thường
    ```ruby
    book = Book.new
    book.name = "Tôi thấy hoa xanh trên cỏ vàng"
    book.image = #một file
    book.save

    ``` 
  - Làm sao để có file để gán vào thuộc tính `image` của book ?? => Ta vẫn sử dụng form để đẩy data lên server chỉ có điều ta sử dụng 1 field đặc biệt trong form để chọn file
    ```ruby
    # Sử dụng form_for sẽ tự nhận diện object, ở đây @book là một instance của model Book, thường được tạo @book = Book.new ở controller action
    <%= form_for @book do |f| %>
      # Upload 1 image 
      <%= f.file_field :image %>
      # Upload nhiều images => phải đổi lại cấu trúc "Gắn" xem ở bước dưới cùng
      <%= form.file_field :images, multiple: true %>

      <%= f.submit 'create book' %>
    <% end %>

    # sử dụng form_tag, cần add thuộc tính `multipart` để cho phép form đc upload file
    <%= form_tag({action: :upload}, multipart: true) do %>
      <%= file_field_tag 'image' %>
    <% end %>
    ```

#### Bước 5: Cách lấy link hình/file từ một model
  - Xem ví dụ bên dưới
    ```ruby
    book = Book.first
    book.image.url # '/url/to/image.png'
    ```

#### === Cấu hình cho để lưu nhiều file/ảnh trong 1 object của model thay vì 1 file/ảnh như trên ===
  - Migration
    ```ruby
    # dùng cho database hỗ trợ json format như postgresql, mysql ...
    rails g migration add_avatars_to_users avatars:json
    rails db:migrate

    # dùng cho SQLite, vẫn dùng string nhưng cần serialize ở model
    rails g migration add_avatars_to_users avatars:string
    rails db:migrate
    ```
  - Model
    ```ruby
    class Book < ActiveRecord::Base
      # Lưu ý, :images là tên column, ImageUploader là tên uploader
      # nhiều hình hình  
      mount_uploaders :images, ImageUploader
      serialize :images, JSON # chỉ add dòng này nếu dùng SQLite
    end
    ```
  - Form
    ```ruby
    <%= form_for @book do |f| %>
      # Upload nhiều images
      <%= form.file_field :images, multiple: true %>
      <%= f.submit 'create book' %>
    <% end %>
    ```

#### === Cấu hình lại uploader để phù hợp nhu cầu ===
  - Cấu hình lại uploader
    ```ruby
    class ImageUploader < CarrierWave::Uploader::Base
      storage :file # nếu để file thì ảnh được upload sẽ được lưu tại máy, nằm trong thư mục `/public`
    
      # Giới hạn một số loại file được upload bằng đuôi file
      def extension_whitelist
        %w(jpg jpeg gif png)
      end
    
      # Chỉ định thư mục chứa ảnh 
      def store_dir
        'public/my/upload/directory'
      end
    end
    ```
  - Nếu cần resize ảnh, giảm chất lượng ảnh ra có thể sử dụng thư viện bên ngoài kết hợp CarrierWave
      - Cài đặt thư viên imagemagick trên máy
        ```bash
        # cho Macbook 
        brew install imagemagick

        # cho Ubuntu 
        https://linuxconfig.org/how-to-install-imagemagick-7-on-ubuntu-18-04-linux
        
        ``` 
      - Cấu hình uploader [(Xem chi tiết)](https://github.com/carrierwaveuploader/carrierwave#adding-versions)
        ```ruby
        class ImageUploader < CarrierWave::Uploader::Base
          include CarrierWave::MiniMagick
          # Tất cả ảnh uplên sẽ resize thành kích thước 800x800 pixcel 
          process resize_to_fit: [800, 800]
          # Ảnh phiên bản thumb có kích thước 200x200
          version :thumb do
            process resize_to_fill: [200,200]
          end
        end

        book = Book.first
        book.image.url # ảnh 800x800
        book.image.thumb.url # ảnh 200x200
        ```