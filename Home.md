### Belong To

When used alone, belongs_to produces a one-directional, one-to-one connection. 
A belongs_to association sets up a connection with another model, such that each instance of the declaring model "belongs to" one instance of the other model. For example, an association that includes authors and books where each book can be assigned to exactly one author.
  
**rails g migration CreateBooks** 

    class CreateBooks < ActiveRecord::Migration[6.0]
      def change
        create_table :authors do |t|
          t.string :name
          t.timestamps
        end

        # adding belongs_to creates field "author_id" and adds it's index too
        # the "belongs_to" still has to be explicitly added to the book model
        create_table :books do |t|
          t.belongs_to :author
          t.string :name
          t.datetime :published_at
          t.timestamps
        end
      end
    end

***

    create_table "authors", force: :cascade do |t|
      t.string "name"
      t.datetime "created_at", precision: 6, null: false
      t.datetime "updated_at", precision: 6, null: false
    end

    create_table "books", force: :cascade do |t|
      t.bigint "author_id"
      t.string "name"
      t.datetime "published_at"
      t.datetime "created_at", precision: 6, null: false
      t.datetime "updated_at", precision: 6, null: false
      t.index ["author_id"], name: "index_books_on_author_id"
    end

**rails db:migrate**

a = Author.create(name: 'Jim Foley')                                                         
Book.create(name: 'Gone With The Wind', author: a)
Book.first.author
Book.first.author.name

b = Book.first
b.author.name

