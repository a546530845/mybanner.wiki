Welcome to the mybanner wiki!<br>
运行如下：<br>
![](https://github.com/a546530845/mybanner/blob/master/app/src/image/4.gif)
主要类为自定义运行类
BannerRelaytiveLayout
主要方法为:
public void updateImages(List<AdvicesBackBean.ContentBean> newsImages) throws Exception {
        this.mNewsImages = newsImages;
        Log.d(TAG, "ImageViews请空前----------->" + views.size());
        views.clear();
        mNewsDots.clear();
        viewIndicator.removeAllViews();

        while (newsImages.size() <= 2){
            newsImages.addAll(newsImages);
        }

        for (int i = 0; i < mNewsImages.size(); i++) {
            ImageView temptView = new ImageView(mContext);
            Log.d(TAG, "homePagerImages.get(" + i + ")----------->" + mNewsImages.get(i));
            String imageurl = mNewsImages.get(i).getUrl();
            imageLoader.displayImage(imageurl, temptView, options, new AnimateFirstDisplayListener());
            //设置大小
            temptView.setLayoutParams(new LinearLayout.LayoutParams(LinearLayout.LayoutParams.MATCH_PARENT, LinearLayout.LayoutParams.MATCH_PARENT));
            temptView.setScaleType(ImageView.ScaleType.FIT_XY);
            temptView.setClickable(true);
            temptView.setEnabled(true);
            // 将homepagerimage对象传给自定义viewpager的adapter，点击后跳转用
            temptView.setTag(mNewsImages.get(i));
            views.add(temptView);
            dot = new ImageView(mContext);// 设置小圆点imageview的参数
            dot.setLayoutParams(new LayoutParams((int)real_dot_width, (int)real_dot_width));
            mNewsDots.add(dot);
            if (i == 0) {
                // 默认进入程序后第一张图片被选中;
                title.setText(mNewsImages.get(i).getName());
                mNewsDots.get(i).setBackgroundResource(R.mipmap.banner_point_selected);
            } else {
                mNewsDots.get(i).setBackgroundResource(R.mipmap.banner_point_unselect);
            }
            LinearLayout.LayoutParams layoutParams = new LinearLayout.LayoutParams(new ViewGroup.LayoutParams(LayoutParams.WRAP_CONTENT,
                    LayoutParams.WRAP_CONTENT));
            layoutParams.leftMargin = 5;
            layoutParams.rightMargin = 5;

            viewIndicator.addView(dot, layoutParams);
        }

        // myAdapter.notifyDataSetChanged();
        myAdapter = new BannerViewPagerAdapter(views, mContext);
        viewPager.setAdapter(myAdapter);
        viewPager.setCurrentItem(newsImages.size() * 100);
        myAdapter.setBannerOnClickListener(bannerOnClickListener);
        if (null == thread) {
            // activity启动两秒钟后，发送一个message，用来将viewPager中的图片切换到下一个
            if (System.currentTimeMillis() - resetTime > intervalTime) {
                thread = new Thread(new Runnable() {

                    @Override
                    public void run() {
                        while (!isStop) {
                            if (!isPause) {
                                if (isUp) {
                                    try {
                                        thread.sleep(intervalTime);
                                    } catch (InterruptedException e) {
                                        // TODO Auto-generated catch block
                                        e.printStackTrace();
                                    }
                                    isUp = false;
                                }
                                // 注意这里是先切换再等待
                                mHandler.sendEmptyMessage(handleChange);
                                try {
                                    thread.sleep(intervalTime);
                                } catch (InterruptedException e) {
                                    // TODO Auto-generated catch block
                                    e.printStackTrace();
                                }
                            }
                        }
                    }
                });
                // 发送一个message，用来将viewPager中的图片切换到下一个
                // mHandler.sendEmptyMessageDelayed(handleChange, intervalTime);
                thread.start();
                resetTime = System.currentTimeMillis();
            }
        }

    }

3.使用方法：<br>
在Activity中使用：<br>
protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        mMyRelaytiveLayout = (BannerRelaytiveLayout) findViewById(R.id.mainfgt_banner);



        List<AdvicesBackBean.ContentBean> lists = new ArrayList<>();
        AdvicesBackBean.ContentBean mContentBean = new AdvicesBackBean.ContentBean();
        mContentBean.setName("我是你的少女阿狸");
        mContentBean.setUrl("https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1523853619054&di=b94e32ee6ec068d2ce6db4f24739f116&imgtype=0&src=http%3A%2F%2Fe.hiphotos.baidu.com%2Fbaike%2Fpic%2Fitem%2Fa9d3fd1f4134970a34d8956994cad1c8a6865dc8.jpg");
        lists.add(mContentBean);
        AdvicesBackBean.ContentBean mContentBean2 = new AdvicesBackBean.ContentBean();
        mContentBean2.setName("我是你的少女阿狸2");
        mContentBean2.setUrl("https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1523853619054&di=56834cd4c8c64a35614360783bdadcc4&imgtype=0&src=http%3A%2F%2Fimg5.duitang.com%2Fuploads%2Fitem%2F201407%2F04%2F20140704230315_wdE4k.thumb.700_0.jpeg");
        lists.add(mContentBean2);
        AdvicesBackBean.ContentBean mContentBean3 = new AdvicesBackBean.ContentBean();
        mContentBean3.setName("我是你的少女阿狸3");
        mContentBean3.setUrl("https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1523853619053&di=bdca79b44bf184c60713e25f2fa00172&imgtype=0&src=http%3A%2F%2Fp2.gexing.com%2Fqqpifu%2F20130114%2F2046%2F50f3fe1658a0d.jpg");
        lists.add(mContentBean3);
        try {
            mMyRelaytiveLayout.setBannerOnClickListener(this);
            mMyRelaytiveLayout.updateImages(lists);
        } catch (Exception e) {
            e.printStackTrace();
        }

    }