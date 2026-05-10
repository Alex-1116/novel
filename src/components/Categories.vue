<template>
  <el-container class="categories-container">
    <el-aside width="150px">
      <el-menu
        :default-active="activeCategory"
        @select="handleSelect"
        class="el-menu-vertical">
        <el-menu-item index="male">
          <span slot="title">男生频道</span>
        </el-menu-item>
        <el-menu-item index="female">
          <span slot="title">女生频道</span>
        </el-menu-item>
        <el-menu-item index="picture">
          <span slot="title">二次元</span>
        </el-menu-item>
        <el-menu-item index="press">
          <span slot="title">出版物</span>
        </el-menu-item>
      </el-menu>
    </el-aside>
    <el-main>
      <div class="category-list">
        <el-row :gutter="20">
          <el-col :span="8" v-for="(item, index) in currentCategories" :key="index">
            <div class="category-item" @click="goToCategory(item.name)">
              <div class="name">{{ item.name }}</div>
              <div class="count">{{ item.bookCount }}本</div>
            </div>
          </el-col>
        </el-row>
      </div>
    </el-main>
  </el-container>
</template>

<script>
export default {
  data() {
    return {
      activeCategory: 'male',
      categories: {
        male: [],
        female: [],
        picture: [],
        press: []
      }
    }
  },
  computed: {
    currentCategories() {
      return this.categories[this.activeCategory] || []
    }
  },
  created() {
    this.getCategories()
  },
  methods: {
    handleSelect(index) {
      this.activeCategory = index
    },
    getCategories() {
      this.$axios.get('/api/cats/lv2/statistics').then(res => {
        if (res.status === 200) {
          this.categories = {
            male: res.data.male || [],
            female: res.data.female || [],
            picture: res.data.picture || [],
            press: res.data.press || []
          }
        }
      })
    },
    goToCategory(name) {
      console.log('Go to category:', name)
      // TODO: 跳转到具体的分类列表页面，比如 /category?gender=male&type=hot&major=玄幻
    }
  }
}
</script>

<style lang="stylus" scoped>
.categories-container
  margin-top 20px
  border 1px solid #cab389
  border-radius 10px
  overflow hidden
  min-height 500px

.el-menu-vertical
  height 100%
  border-right 1px solid #cab389
  background-color #f9f9f9

.el-menu-item.is-active
  background-color #fff
  color #cab389
  font-weight bold
  border-left 4px solid #cab389

.category-list
  padding 20px

.category-item
  border 1px solid #eee
  border-radius 5px
  padding 15px
  margin-bottom 20px
  text-align center
  cursor pointer
  transition all 0.3s ease
  background-color #fafafa

  &:hover
    border-color #cab389
    box-shadow 0 2px 12px 0 rgba(0, 0, 0, 0.1)
    transform translateY(-2px)
    background-color #fff

  .name
    font-size 16px
    font-weight bold
    color #333
    margin-bottom 8px

  .count
    font-size 12px
    color #999
</style>
