<template>
	<view class='seckill'>
		<view class='header' @click="goSeckillList">
			<view class='title'>
				<text class='seckill-text'>限时秒杀</text>
				<view class='countdown' v-if="countdownData">
					<text class='countdown-text'>距结束</text>
					<text class='time-box'>{{countdownData.hours}}</text>
					<text class='colon'>:</text>
					<text class='time-box'>{{countdownData.minutes}}</text>
					<text class='colon'>:</text>
					<text class='time-box'>{{countdownData.seconds}}</text>
				</view>
			</view>
			<view class='more'>
				<text>更多</text>
				<text class='arrow'>></text>
			</view>
		</view>
		<scroll-view class='srcoll-view' scroll-x>
			<view class='list_item' v-for="(item, index) in productList" :key="index" @click="goSeckillDetail(item)">
				<view class='product-img'>
					<image :src='item.default_imgurl' class="img"></image>
					<view class='seckill-tag' v-if="item.seckill_tag">秒杀</view>
				</view>
				<view class='product-info'>
					<text class='product-name'>{{item.name}}</text>
					<view class='price-row'>
						<text class='seckill-price'>¥{{item.seckill_price}}</text>
						<text class='original-price'>¥{{item.orgin_price}}</text>
					</view>
					<view class='progress-bar' v-if="item.sold_percent !== undefined">
						<view class='progress-bg'>
							<view class='progress-fill' :style="{width: item.sold_percent + '%'}"></view>
						</view>
						<text class='progress-text'>已抢{{item.sold_percent}}%</text>
					</view>
				</view>
			</view>
			<view class='list_item empty-item' v-if="productList.length === 0">
				<text class='empty-text'>暂无秒杀商品</text>
			</view>
		</scroll-view>
	</view>
</template>

<script>
	import { mapState } from 'vuex'
	import { seckillList } from '@/common/api/index.js'
	import { baseURL } from '@/common/utils/config'
	export default {
		name: 'seckill',
		props: {
			data: {
				type: Object,
				required: true
			}
		},
		data() {
			return {
				baseURL: baseURL,
				productList: [],
				countdownData: null,
				countdownTimer: null,
				endTime: 0
			};
		},
		computed: {
			...mapState([
				'userInfo'
			])
		},
		created() {
			this.getSeckillList()
			this.initCountdown()
		},
		destroyed() {
			if (this.countdownTimer) {
				clearInterval(this.countdownTimer)
			}
		},
		methods: {
			initCountdown() {
				const now = Date.now()
				const tomorrow = new Date()
				tomorrow.setDate(tomorrow.getDate() + 1)
				tomorrow.setHours(0, 0, 0, 0)
				this.endTime = tomorrow.getTime()
				this.updateCountdown()
				this.countdownTimer = setInterval(() => {
					this.updateCountdown()
				}, 1000)
			},
			updateCountdown() {
				const now = Date.now()
				const diff = this.endTime - now
				if (diff <= 0) {
					this.initCountdown()
					return
				}
				const hours = Math.floor((diff % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60))
				const minutes = Math.floor((diff % (1000 * 60 * 60)) / (1000 * 60))
				const seconds = Math.floor((diff % (1000 * 60)) / 1000)
				this.countdownData = {
					hours: hours.toString().padStart(2, '0'),
					minutes: minutes.toString().padStart(2, '0'),
					seconds: seconds.toString().padStart(2, '0')
				}
			},
			getSeckillList() {
				seckillList({
					user_id: this.userInfo.id || 0,
					page: 1,
					limit: 5
				}).then(res => {
					if (res.data.code === 0 || res.data.data) {
						this.productList = res.data.data || this.getMockData()
					} else {
						this.productList = this.getMockData()
					}
				}).catch(() => {
					this.productList = this.getMockData()
				})
			},
			getMockData() {
				return [
					{
						id: 1,
						pid: 1,
						supply_id: 1,
						name: '精选红酒精装礼盒',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=wine%20bottle%20red%20wine%20gift%20box%20product%20photo&image_size=square',
						seckill_price: 99.00,
						orgin_price: 299.00,
						sold_percent: 75,
						seckill_tag: true
					},
					{
						id: 2,
						pid: 2,
						supply_id: 1,
						name: '进口牛排套餐',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=premium%20steak%20set%20product%20photo%20food&image_size=square',
						seckill_price: 168.00,
						orgin_price: 398.00,
						sold_percent: 50,
						seckill_tag: true
					},
					{
						id: 3,
						pid: 3,
						supply_id: 1,
						name: '有机水果礼盒',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=organic%20fruit%20gift%20box%20fresh%20product%20photo&image_size=square',
						seckill_price: 58.00,
						orgin_price: 128.00,
						sold_percent: 90,
						seckill_tag: true
					},
					{
						id: 4,
						pid: 4,
						supply_id: 1,
						name: '进口零食大礼包',
						default_imgurl: 'https://trae-api-cn.mchost.guru/api/ide/v1/text_to_image?prompt=imported%20snacks%20gift%20pack%20product%20photo&image_size=square',
						seckill_price: 39.90,
						orgin_price: 89.90,
						sold_percent: 30,
						seckill_tag: true
					}
				]
			},
			goSeckillList() {
				uni.navigateTo({
					url: '/packageB/pages/seckill/index'
				})
			},
			goSeckillDetail(item) {
				uni.navigateTo({
					url: '/packageB/pages/seckill-detail/index?seckill_id=' + item.id + '&pid=' + item.pid + '&supply_id=' + item.supply_id
				})
			}
		}
	}
</script>

<style lang="less" scoped>
	@import '../../../common/css/variables.less';
	.seckill {
		background-color: #fff;
		margin-bottom: 20upx;

		.header {
			display: flex;
			justify-content: space-between;
			align-items: center;
			padding: 20upx 30upx;
			background: linear-gradient(90deg, #ff4d4f 0%, #ff7875 100%);

			.title {
				display: flex;
				align-items: center;

				.seckill-text {
					color: #fff;
					font-size: 32upx;
					font-weight: bold;
					margin-right: 20upx;
				}

				.countdown {
					display: flex;
					align-items: center;

					.countdown-text {
						color: #fff;
						font-size: 24upx;
						margin-right: 10upx;
					}

					.time-box {
						background-color: #fff;
						color: #ff4d4f;
						font-size: 24upx;
						font-weight: bold;
						padding: 4upx 8upx;
						border-radius: 4upx;
						min-width: 36upx;
						text-align: center;
					}

					.colon {
						color: #fff;
						font-size: 24upx;
						font-weight: bold;
						margin: 0 4upx;
					}
				}
			}

			.more {
				display: flex;
				align-items: center;
				color: #fff;
				font-size: 26upx;

				.arrow {
					margin-left: 5upx;
				}
			}
		}

		.srcoll-view {
			white-space: nowrap;
			padding: 20upx 10upx;
		}

		.list_item {
			width: 240upx;
			display: inline-block;
			margin: 0 10upx;
			vertical-align: top;

			.product-img {
				position: relative;
				width: 240upx;
				height: 240upx;
				border-radius: 8upx;
				overflow: hidden;

				.img {
					width: 100%;
					height: 100%;
				}

				.seckill-tag {
					position: absolute;
					top: 10upx;
					left: 10upx;
					background: linear-gradient(135deg, #ff4d4f 0%, #fa8c16 100%);
					color: #fff;
					font-size: 20upx;
					padding: 4upx 12upx;
					border-radius: 4upx;
				}
			}

			.product-info {
				padding: 10upx 5upx;

				.product-name {
					display: -webkit-box;
					-webkit-box-orient: vertical;
					-webkit-line-clamp: 2;
					overflow: hidden;
					font-size: 24upx;
					color: #333;
					line-height: 1.4;
					height: 68upx;
				}

				.price-row {
					display: flex;
					align-items: baseline;
					margin: 10upx 0;

					.seckill-price {
						color: #ff4d4f;
						font-size: 28upx;
						font-weight: bold;
					}

					.original-price {
						color: #999;
						font-size: 22upx;
						text-decoration: line-through;
						margin-left: 10upx;
					}
				}

				.progress-bar {
					display: flex;
					align-items: center;

					.progress-bg {
						flex: 1;
						height: 16upx;
						background-color: #fff1f0;
						border-radius: 8upx;
						overflow: hidden;

						.progress-fill {
							height: 100%;
							background: linear-gradient(90deg, #ff4d4f 0%, #fa8c16 100%);
							border-radius: 8upx;
						}
					}

					.progress-text {
						font-size: 20upx;
						color: #ff4d4f;
						margin-left: 8upx;
						white-space: nowrap;
					}
				}
			}

			&.empty-item {
				width: 100%;
				display: flex;
				justify-content: center;
				align-items: center;
				height: 200upx;

				.empty-text {
					color: #999;
					font-size: 28upx;
				}
			}
		}
	}
</style>
